# power-openapi-models (Rust)

Typed [`serde`](https://serde.rs) models for the Sienna power system data
format — every component, association, and time series row — generated from
the same SiennaSchemas release as the
[Python](https://pypi.org/project/power-openapi-models/) and
[TypeScript](https://www.npmjs.com/package/@sienna-platform/power-openapi-models)
packages. All three ship in lockstep: one version, one `v*` tag.

**What this is not:** a power-flow solver, an optimization framework, or a
simulation engine. These models carry no numerics; they are the input format,
not the tool.

## Install

```sh
cargo add power-openapi-models
```

The crate reports the schema release it was generated from:

```rust
assert!(power_openapi_models::SCHEMA_VERSION.starts_with('v'));
println!(
    "power-openapi-models {} / SiennaSchemas {}",
    power_openapi_models::VERSION,
    power_openapi_models::SCHEMA_VERSION,
);
```

## Quickstart

A system document holds components bucketed by type name. `components` stays
untyped JSON, because a bucket's type is only known from its key; convert an
entry to its generated type to work with it.

```rust
use power_openapi_models::document::{document_to_string, parse_document};
use power_openapi_models::generated::ACBus;
use serde_json::{json, Value};

let text = json!({
    "schema_version": power_openapi_models::schema_version::current_schema_version(),
    "components": {
        "ACBus": [{
            "id": 3, "number": 101, "name": "BUS 101", "available": true,
            "bustype": "REF", "base_voltage": 138.0
        }]
    },
    "supplemental_attributes": [],
    "supplemental_attribute_associations": [],
    "plant_associations": [],
    "combined_cycle_associations": [],
    "service_associations": [],
    "time_series_associations": [],
    "time_series_storage_file": null
})
.to_string();

let doc = parse_document(&text)?;
let bus: ACBus = serde_json::from_value(Value::Object(doc.components["ACBus"][0].clone()))?;
assert_eq!(bus.name, "BUS 101");
assert_eq!(bus.base_voltage, Some(138.0));

// Reading then writing reproduces a document in canonical form byte for byte.
let written = document_to_string(&doc)?;
assert_eq!(parse_document(&written)?, doc);
# Ok::<(), Box<dyn std::error::Error>>(())
```

Read and write files with `read_document` / `write_document`. `PortfolioDocument`
has the same set: `read_portfolio_document`, `write_portfolio_document`.

## Schema versions

Every document carries `schema_version`. A read compares it with this crate's
(`schema_version::current_schema_version()`) on the raw JSON, before decoding, and
fails with `DocumentError::Version` unless the document is `current` or
`upgradable` (written by an older release of the same compatibility line). The
rule is `schema_version::check_schema_version`.

Writes stamp this crate's version. To keep the version a document was read at,
pass `SchemaVersionTarget::Source`:

```rust,no_run
use power_openapi_models::document::{read_document, write_document, SchemaVersionTarget};

let doc = read_document("system.json")?;
println!("read at schema {}", doc.get_source_schema_version());
write_document(&doc, "out.json", SchemaVersionTarget::Source)?;
# Ok::<(), Box<dyn std::error::Error>>(())
```

For a document read at an older version, a source write checks the encoded
document against that version's strict bundle in `bundles/<version>/` and lists
every path it holds that the older schema does not know; nothing is dropped. It
needs the `source-version` cargo feature and fails without it.
`write_document_with_bundles` takes the bundle directory explicitly. `upgrade_document`
and `upgrade_portfolio_document` read a file and rewrite it at the current version.

## Validation

The generated types check shape: a missing field, a wrong type, or a property
the schema does not know. They accept a reserved feature name or a number out of
its bounds. The `validate` cargo feature adds `validate::Validator`, which
checks a value against one definition of this crate's strict bundle: a component
type, or a row type such as `TimeSeriesAssociation`. The bundle is compiled in, so
the check needs no filesystem.

```rust
# #[cfg(feature = "validate")] {
use power_openapi_models::validate::Validator;
use serde_json::json;

// Compile once, then check every row with it.
let rows = Validator::new("TimeSeriesAssociation")?;
let row = json!({
    "association_id": 1, "owner_id": 7, "owner_type": "ThermalStandard",
    "owner_category": "Component", "time_series_type": "SingleTimeSeries",
    "name": "max_active_power", "features": {"resolution": "high"},
    "uri": "6044a282e6ea37af7982ca551b8d5dca932fe4fb696bf9cfa14e7316e2693286",
    "element_type": "f64", "element_shape": [],
    "initial_timestamp": "2030-01-01T00:00:00Z", "resolution": "PT1H", "length": 24
});
// `resolution` is a reserved feature name.
assert!(rows.validate(&row).is_err());
# }
# Ok::<(), Box<dyn std::error::Error>>(())
```

`violations` returns every offending path as `/json/pointer: reason`; a failed
`oneOf` reports its closest branch, so a time series row reports against its own
type. `format` is an annotation and is not checked; from schema 0.4.0, every timestamp
also has a `pattern`, which is checked with ECMA-262 semantics.

## Units

`units` holds the unit of each field that the schema annotates, generated from the
SiennaSchemas `x-unit` annotations. A field has a fixed unit, or a sibling field
selects it, such as `power_units`. Types and fields use their Rust names.

```rust
use power_openapi_models::generated::UnitSystem;
use power_openapi_models::units::{conversion_factor, field_unit, unit_base, FieldUnit};

if let Some(FieldUnit::Discriminated { discriminator, units }) =
    field_unit("ThermalStandard", "active_power_setpoint")
{
    assert_eq!(discriminator, "power_units");
    let natural = units.iter().find(|(k, _)| *k == UnitSystem::NaturalUnits.as_str());
    assert_eq!(natural.map(|(_, u)| u.unit), Some("MW"));
}
assert_eq!(unit_base("ACBus", "voltage_setpoint"), Some("base_voltage"));
assert_eq!(conversion_factor("ActivePower", "kW"), Some(0.001));
```

## Layout

| Module | Contents |
|---|---|
| `infrastructure_core`, `core`, `operations`, `investments`, `dynamics`, `timeseries` | The types of one SiennaSchemas spec, as the other packages' domain modules. |
| `generated` | Every generated type, including the enums generated for inline schemas. |
| `document` | `SystemDocument`, `PortfolioDocument`, and their JSON I/O. Hand-written. |
| `validate` | `Validator`, the schema check behind the `validate` feature. Hand-written. |
| `units` | The unit of each annotated field, and the unit conversion factors. |

Type names are the schema titles verbatim (`ACBus`, `AGC`), with one exception
that is not a valid Rust type name: `FromTo_ToFrom` is `FromToToFrom`. Field names are the schema's property names in
snake case; where a property is not (`K_d`), `#[serde(rename)]` keeps the wire key.

## Behaviour worth knowing

**Schema defaults are not filled in.** A schema `default` documents the value a consumer assumes when a field is absent.
No SDK inserts it: the Python, TypeScript, Rust and Julia packages all behave the same
way. An omitted optional field stays absent, so reading and writing a document never adds
a value the producer did not write. A field the schema marks `required` stays required,
even when it has a default. The one exception is a `const` field, such as a discriminator
(`time_series_type`, `curve_type`): the schema fixes its value, so it is always set. To
use a default, apply it where you read the field. The schema reference lists every
default.

```rust
use power_openapi_models::generated::CostCurve;
use serde_json::json;

let linear = |slope: f64| json!({
    "curve_type": "INPUT_OUTPUT",
    "function_data": {"function_type": "LINEAR", "constant_term": 0.0, "proportional_term": slope}
});
// `vom_cost` and `power_units` are required; their schema defaults are not inserted.
assert!(serde_json::from_value::<CostCurve>(json!({"value_curve": linear(1.0)})).is_err());
let curve: CostCurve = serde_json::from_value(json!({
    "value_curve": linear(1.0), "vom_cost": linear(0.0), "power_units": "NATURAL_UNITS"
}))?;
// `variable_cost_type` is a `const`, so it is always set.
assert_eq!(serde_json::to_value(&curve)?["variable_cost_type"], "COST");
# Ok::<(), Box<dyn std::error::Error>>(())
```

**Unknown properties are rejected.** Every generated struct denies a property
its schema does not list, as the strict bundles and the two document types do, so
a misspelled field is an error rather than a silently dropped value. The
exceptions are the string-keyed maps below, whose schemas allow any key.

**Enums reject unlisted values**, including the integer ones (`curve_style`
accepts `0` and `1`, nothing else).

**Timestamps follow RFC 3339.** A `format: date-time` field is a
`timestamp::OffsetDateTime`: it needs `Z` or a UTC offset, and it keeps the offset. A
`format: date-time-local` field is a `timestamp::LocalDateTime`: it has no offset, and it is
a wall clock that names no instant. A field that takes either form, such as a series'
`initial_timestamp` from schema 0.4.0, is a `timestamp::Timestamp`. They parse the same
forms as the schema `pattern` (uppercase `T` and `Z`, seconds, at most three fractional
digits) and write the same forms, with `Z` for a zero offset.

```rust
use power_openapi_models::timestamp::{OffsetDateTime, Timestamp};

assert!(matches!("2024-01-01T00:00:00".parse::<Timestamp>()?, Timestamp::Local(_)));
let at: OffsetDateTime = "2024-01-01T02:00:00+02:00".parse()?;
assert_eq!(at.to_string(), "2024-01-01T02:00:00+02:00");
assert!("2024-01-01 00:00:00Z".parse::<Timestamp>().is_err());
# Ok::<(), String>(())
```

**String-keyed maps** (`MinMaxByKey`, `TimeSeriesFeatures`, …) are structs
holding a flattened `additional_properties` map.

**Floats round-trip exactly.** `serde_json`'s default parser can land one ULP off;
this crate enables `float_roundtrip` so a value written is the value read.

**Documents follow the Python package's write rules.** Top-level keys and
`components` keys are sorted, everything else keeps input order, the file ends in
a newline, and unknown keys are rejected. A `frequency` must be positive, and
`time_series_storage_file` (and `base_system_file` on a portfolio) must be
present, though it may be `null`.

## Generation

Everything under `src/` except `lib.rs` and `document.rs` is generated. Fixes go
in [`codegen/rust/`](../codegen/rust/), never in the output. See
[CONTRIBUTING.md](../CONTRIBUTING.md).

## License

BSD 3-Clause. See [LICENSE](LICENSE).
