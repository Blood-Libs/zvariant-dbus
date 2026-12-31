# Changelog

All notable changes to `zvariant_dbus` (`Blood-Libs/zvariant-dbus`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Signature & Identifier Engine (`signature.blood`):**
  - Strict D-Bus Specification v0.27 & GLib GVariant signature parser/validator (`<= 255` bytes,
    max nesting depth 32 structs / 32 arrays / 64 containers, forbids empty structs `()`, dict
    entries outside `a{KV}`, non-basic dict keys, and `mT` in D-Bus format).
  - Zero-allocation `SigCursor` (`@derive(Copy)`, `@budget(max_heap_allocs: 0)` proven), exact
    `alignment(sig, format)` for both D-Bus and GVariant, GVariant `fixed_size(sig)` layout
    computation, and owned `Signature` AST with canonical formatting.
  - Zero-allocation D-Bus identifier validators: `validate_object_path`, `validate_bus_name`,
    `validate_interface_name`, `validate_member_name`, `validate_error_name`.
- **D-Bus Wire Codec & Message Envelope (`dbus.blood`):**
  - Zero-allocation streaming `DbusReader` (`@derive(Copy)`, LE `'l'` and BE `'B'`, strict
    zero-padding checks, strict `0`/`1` boolean checks, 8-byte empty-array alignment, UTF-8 &
    interior/trailing NUL checks).
  - Single-pass `DbusWriter` over `std.bytes.Bytes` with in-place `u32` array length backpatching.
  - Complete D-Bus Message Envelope codec (`parse_dbus_message_header`, `HeaderFieldIter`,
    `decode_dbus_message`, `encode_dbus_message`) with 16-byte header, `a(yv)` header fields,
    and 8-byte body alignment.
  - Dynamic `decode_dbus_value` / `encode_dbus_value` (`to_dbus_bytes` / `from_dbus_bytes`).
- **GLib GVariant Codec (`gvariant.blood`):**
  - Minimum-width Little-Endian framing offsets (`1`/`2`/`4`/`8` bytes).
  - Zero-allocation streaming `GVariantArrayIter`, `GVariantStructCursor`, `gv_split_dict_entry`,
    `gv_split_variant`, and `gv_unwrap_maybe`.
  - Full round-trip `encode_gvariant_value` / `decode_gvariant_value` for fixed and variable
    structs/arrays/dicts, NUL-terminated strings, `[value][\0][signature]` variants, and `Maybe` (`mT`).
- **Verification Suite:**
  - 37 tests across `signature_tests.blood`, `dbus_tests.blood`, and
    `gvariant_and_property_tests.blood`, including 3 `@budget(max_heap_allocs: 0)` proofs,
    `1B`/`2B`/`4B` GVariant framing-offset tests, and 6 `std.Tape` round-trip & zero-trap fuzz tests.
