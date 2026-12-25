# blood-avro

Pure-Blood Apache Avro binary codec, JSON schema parser, Parsing Canonical Form (PCF) and CRC-64-AVRO Rabin fingerprints, schema evolution / resolution, and Object Container File (OCF) reader/writer.

- **Zero `unsafe`, zero FFI** — 100% pure Blood targeting toolchain `0.0.22`.
- **Capability-minimal** — the core `avro` library declares `caps: []`; filesystem container helpers live in the separate `avro.io` package with explicit `caps: [.Fs]`.
- **Bounded & crash-free** — every decoder enforces configurable `Limits` (`max_depth`, `max_bytes`, `max_items`, `max_block_count`) and returns typed `avro.Error` values instead of trapping on corrupt or truncated input.

## Install

Add the core capability-free library to a Blood project:

```sh
blood pkg add github:travisjeffery/blood-avro@v0.1.0
```

If you also want the optional filesystem helpers (`avro.io`, requiring `.Fs`):

```sh
blood pkg add github:travisjeffery/blood-avro@v0.1.0 --path io --caps Fs
```

## Usage

All examples below are compiled and verified in [`examples/src/main.blood`](examples/src/main.blood) and [`examples/src/main_tests.blood`](examples/src/main_tests.blood).

### Parse a schema, compute Parsing Canonical Form and CRC-64-AVRO fingerprint

```blood
let schema = avro.parse_schema(r#"{
    "type": "record",
    "name": "User",
    "namespace": "example.avro",
    "doc": "A user record",
    "fields": [
        {"name": "name", "type": "string"},
        {"name": "favorite_number", "type": ["int", "null"], "default": 0}
    ]
}"#)?

let pcf = avro.canonical_form(schema)?
let fp = avro.rabin_fingerprint(schema)?
```

### Binary encode and decode

```blood
let schema = avro.parse_schema(r#"{
    "type": "record",
    "name": "Event",
    "namespace": "example.avro",
    "fields": [
        {"name": "id", "type": "long"},
        {"name": "tags", "type": {"type": "array", "items": "string"}},
        {"name": "payload", "type": ["null", "bytes"], "default": null}
    ]
}"#)?

let datum = avro.Value.Record([
    avro.RecordField.new("id", .Long(42)),
    avro.RecordField.new("tags", .Array([.String("alpha"), .String("beta")])),
    avro.RecordField.new("payload", avro.Value.union_branch(1, .Bytes(std.bytes.of_str("hello")))),
])

let wire = avro.encode(schema, datum)?
let decoded = avro.decode(schema, wire)?
```

### Schema evolution (writer to reader resolution)

```blood
let writer = avro.parse_schema(r#"{
    "type": "record",
    "name": "Metric",
    "fields": [
        {"name": "count", "type": "int"},
        {"name": "legacy_note", "type": "string"}
    ]
}"#)?

let reader = avro.parse_schema(r#"{
    "type": "record",
    "name": "Metric",
    "fields": [
        {"name": "source", "type": "string", "default": "unknown"},
        {"name": "total", "type": "long", "aliases": ["count"]}
    ]
}"#)?

let written = avro.Value.Record([
    avro.RecordField.new("count", .Int(100)),
    avro.RecordField.new("legacy_note", .String("dropped by reader")),
])

let wire = avro.encode(writer, written)?
let evolved = avro.decode_resolved(writer, reader, wire)?
// Record{source: "unknown", total: Long(100)}
```

### Object Container Files (in-memory and on-disk)

In-memory (`avro`, `caps: []`):

```blood
let schema = avro.parse_schema(r#"{
    "type": "record",
    "name": "Point",
    "fields": [
        {"name": "x", "type": "double"},
        {"name": "y", "type": "double"}
    ]
}"#)?

let values: Vec<avro.Value> = [
    .Record([avro.RecordField.new("x", .Double(1.5)), avro.RecordField.new("y", .Double(-2.5))]),
    .Record([avro.RecordField.new("x", .Double(3.0)), avro.RecordField.new("y", .Double(4.0))]),
]

let ocf = avro.write_container(
    schema,
    values,
    avro.ContainerOptions { codec: .Deflate, block_size: 1 },
)?
let data = avro.read_container(ocf)?
```

On-disk (`avro.io`, `caps: [.Fs]`):

```blood
avro.io.write_file("logs.avro", schema, rows, avro.ContainerOptions { codec: .Snappy, block_size: 1 })?
let data = avro.io.read_file("logs.avro")?
```

## API Overview

### Schemas and Fingerprints (`src/schema.blood`, `src/canonical.blood`)
- `avro.parse_schema(json)` / `avro.parse_schema_with(json, limits)` — parses Avro JSON schemas: primitives (`null`, `boolean`, `int`, `long`, `float`, `double`, `bytes`, `string`), complex types (`record`, `enum`, `array`, `map`, `union`, `fixed`), logical types (`decimal`, `uuid`, `date`, `time-millis`, `time-micros`, `timestamp-millis`, `timestamp-micros`, `local-timestamp-millis`, `local-timestamp-micros`, `duration`), namespaces, aliases, self-recursive named references, and validated default values (including ISO-8859-1 byte defaults and first-branch union defaults).
- `avro.canonical_form(schema)` — produces the Apache Avro Parsing Canonical Form (PCF).
- `avro.rabin_fingerprint(schema)` / `avro.rabin_fingerprint_bytes(bytes)` / `avro.rabin_fingerprint_le(schema)` — CRC-64-AVRO Rabin fingerprinting.
- `avro.single_object_header(schema)` / `avro.single_object_encode(schema, value)` / `avro.parse_single_object_header(data)` — Avro Single-Object Encoding (`0xC3 0x01` + 8-byte LE fingerprint).

### Binary Codec (`src/varint.blood`, `src/binary.blood`, `src/value.blood`)
- `avro.encode(schema, value)` / `avro.encode_with(schema, value, options)` / `avro.encode_into(schema, value, mut out)` — zig-zag varints for `int`/`long`, little-endian IEEE 754 `float`/`double`, length-prefixed `bytes`/`string`, positive or negative-count sized blocks for `array`/`map`, records, enums, unions, and fixed bytes.
- `avro.decode(schema, data)` / `avro.decode_with(schema, data, limits)` / `avro.decode_prefix(schema, data, mut pos, limits)` — bounded decoding with strict trailing-byte and UTF-8 validation.
- `avro.skip_datum(schema, data, mut pos, limits)` — zero-allocation skipping with O(1) jumps over negative-count blocks.
- `avro.Value` with bitwise-exact float/double equality, `Duration` helpers (`from_duration` / `as_duration`), and borrowing accessors (`field_view`, `map_get_view`, `as_str_view`, `as_bytes_view`).

### Schema Evolution / Resolution (`src/resolve.blood`)
- `avro.decode_resolved(writer, reader, data)` / `avro.decode_resolved_with(...)` / `avro.decode_resolved_prefix(...)` — full Avro spec schema resolution:
  - Numeric promotions (`int -> long -> float -> double`) and `string <-> bytes`
  - Record field reordering by name, reader defaults for added fields, zero-allocation skipping of extra writer fields
  - Record, enum, fixed, and field aliases (including namespace-qualified aliases)
  - Enum symbol reordering and Avro 1.9+ enum default symbol fallback
  - Writer unions, reader unions (preferring exact matches before promotions), and union-to-union matching
- `avro.check_compatibility(writer, reader)` / `avro.can_read(writer, reader)` — static backward-compatibility checks with cycle detection for recursive records.

### Object Container Files (`src/container.blood`, `io/src/io.blood`)
- Codecs: `Codec.Null` (`"null"`), `Codec.Deflate` (`"deflate"`, raw RFC 1951 via `std.compress.deflate`), and `Codec.Snappy` (`"snappy"`, raw Snappy via Blood's `snappy` package + 4-byte big-endian IEEE CRC-32 via `std.hash.crc32`).
- Streaming: `ContainerWriter` (`new`, `header`, `append`, `flush_block`, `finish`) and `ContainerReader` (`open`, `open_with`, `header`, `next_block`, `next_block_resolved`, `read_all`, `read_all_resolved`).
- One-shot: `write_container`, `read_container`, `read_container_with`, `read_container_resolved`, `read_container_resolved_with`.
- Filesystem helpers (`avro.io`): `read_file`, `read_file_with`, `read_file_resolved`, `read_file_resolved_with`, `write_file`.

### Errors and Limits (`src/error.blood`)
- All fallible functions fail with typed `avro.Error { kind: ErrorKind, message: str, offset: u64 }` (and `std.sys.IoError` for `avro.io`).
- `avro.Limits` bounds recursion depth (`max_depth`), single byte/string/block payload size (`max_bytes`), total items (`max_items`), and objects per block (`max_block_count`).

## Architecture

```text
.
├── workspace.blood        # Workspace root pinned to Blood toolchain 0.0.22
├── package.blood          # `avro` core library (caps: [], deps: [snappy])
├── src/                   # Core schema, canonical/Rabin, binary, resolution, OCF, and tests
├── io/                    # `avro.io` filesystem helpers (caps: [.Fs])
└── examples/              # `avro.examples` runnable binary (separate workspace member)
```

- **Named and recursive schemas:** `Schema` stores a `root: SchemaNode` alongside a `named: Map<str, SchemaNode>` table keyed by resolved fullname. Named definitions are stored inline on first occurrence and referenced as `SchemaNode.Ref(fullname)` on subsequent or recursive occurrences, allowing cyclic types (e.g. linked lists) without reference counting or heap cycles.
- **Pure sync markers:** To keep `avro` at `caps: []` (no `.Random` requirement), `ContainerWriter` derives a deterministic 16-byte sync marker from the header metadata when `ContainerOptions.sync` is `.None`; callers that need random markers pass `sync: .Some(marker)`.
- **Separate examples member:** The runnable `main` lives in `examples/` rather than the root library package so consumers fetching `blood-avro` never inherit executable capabilities or grants.

## Capabilities

| Package | Path | `caps` | `test_caps` | Notes |
| --- | --- | --- | --- | --- |
| `avro` | `.` | `[]` | `[]` | Pure in-memory schemas, binary codec, resolution, and OCF (`snappy` dep also has `caps: []`) |
| `avro.io` | `io/` | `[.Fs]` | `[.Env, .Fs]` | Filesystem OCF read/write (`needs { std.sys.Fs }`) |
| `avro.examples` | `examples/` | `[.Fs, .Stdio]` | `[.Env, .Fs, .Stdio]` | Runnable example binary |

## Testing

```sh
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
blood build avro.examples.main -o ./avro-examples && ./avro-examples
```

Tests include:
- Unit and specification-vector tests for schemas, PCF, CRC-64-AVRO fingerprints, binary encoding/decoding, negative block counts, schema evolution, Object Container Files (`null`, `deflate`, `snappy`), and `avro.io` (`MemFs` and `TempDir`).
- `pkg/verify` property-based tests (`src/verify_tests.blood`) verifying zig-zag varint invertibility, binary round-trips on arbitrary complex values, crash-free decoding on arbitrary byte sequences (both binary and container decoders), self-resolution identity, and multi-block container round-trips across all codecs.

## Status

- **Toolchain:** Blood `0.0.22` (pre-alpha; Blood has no backwards-compatibility guarantees before 1.0).
- **Cryptography / hashing note:** Blood's `std.crypto`, `std.hash` BLAKE3, and TLS packages are pre-alpha and unaudited and are not for production security use. `blood-avro` itself does not use cryptographic primitives — it uses only non-cryptographic CRC-64-AVRO (schema fingerprints), IEEE CRC-32 (Avro Snappy block checksums), and FNV-1a (default deterministic sync markers).

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Travis Jeffery.
