# `zvariant_dbus` (`Blood-Libs/zvariant-dbus`)

Pure Blood (`v0.0.26`) zero-allocation binary wire codec for **D-Bus Wire Format (Specification v0.27)**
and **GLib GVariant**, with a strict D-Bus type signature & identifier validator, full D-Bus message
envelope framing, and dynamic `Value` encoding/decoding — inspired by `dbus2/zbus` (`zvariant 5.15.2`).

- **Zero capabilities:** `caps: []`
- **Zero `unsafe` / zero `extern service`:** 100% pure Blood, zero external dependencies (`std` only)
- **Zero-allocation streaming decoders:** `@derive(Copy)` streaming readers proven `@budget(max_heap_allocs: 0)`
- **Universal targets:** Native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports)

## Modules

| Module | Scope |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `WireError`, `Format`, `Endian`, `ByteSpan`, `padding_for`, `align_up` |
| `signature.blood` | Strict D-Bus & GVariant signature validator (`<= 255B`, depth `<= 32` structs / `<= 32` arrays / `<= 64` total), zero-alloc `SigCursor`, exact `alignment(sig, format)` & GVariant `fixed_size(sig)`, owned `Signature` AST, and validators for `ObjectPath`, `BusName`, `InterfaceName`, `MemberName`, `ErrorName` |
| `value.blood` | Owned dynamic `Value` & `DictEntry` tree supporting all 13 basic types, `Variant`, `Array`, `Struct`, `Dict`, GVariant `Maybe`, and bit-exact IEEE-754 `F64Bits` |
| `dbus.blood` | Zero-alloc streaming `DbusReader` (LE `'l'` & BE `'B'`, strict zero-padding, strict `bool`, 8-byte empty-array alignment), single-pass `DbusWriter` with in-place `u32` backpatching, full D-Bus Message Envelope (`parse_dbus_message_header`, `HeaderFieldIter`, `decode_dbus_message`, `encode_dbus_message`), and dynamic `decode_dbus_value` / `encode_dbus_value` |
| `gvariant.blood` | Minimum-width LE framing offsets (`1`/`2`/`4`/`8` bytes), zero-alloc streaming `GVariantArrayIter`, `GVariantStructCursor`, `gv_split_dict_entry`, `gv_split_variant`, `gv_unwrap_maybe`, and full round-trip `encode_gvariant_value` / `decode_gvariant_value` (fixed vs. variable structs/arrays/dicts, NUL-terminated strings, variants, `Maybe` `mT`) |

## Feature Parity Matrix vs. `zvariant 5.15.2`

| Capability | `zvariant 5.15.2` (Rust) | `zvariant_dbus v0.1.0` (Blood) |
|---|---|---|
| D-Bus Wire Format LE (`'l'`) & BE (`'B'`) | Full | Full (`DbusReader` / `DbusWriter`) |
| Strict zero-padding & `0`/`1` boolean checks | Full | Full (`NonZeroPadding`, `InvalidBool`) |
| Empty array element alignment (e.g. `a(tt)` -> 8B) | Full | Full |
| D-Bus Message Envelope (16B header + `a(yv)` + 8B body) | via `zbus` | Built-in (`parse_dbus_message_header`, `HeaderFieldIter`, `decode/encode_dbus_message`) |
| GLib GVariant (`1`/`2`/`4`/`8`B LE framing offsets) | `feature = "gvariant"` | Built-in (`GVariantArrayIter`, `GVariantStructCursor`, `encode/decode_gvariant_value`) |
| GVariant `Maybe` (`mT`: fixed, variable, nested) | `feature = "gvariant"` | Built-in (`gv_unwrap_maybe`, `Value.Maybe`) |
| Signature validation (`<= 255B`, depth `32/32/64`) | Full | Full + zero-alloc `SigCursor` |
| `ObjectPath`, `BusName`, `InterfaceName`, `MemberName`, `ErrorName` | `ObjectPath` + `zbus_names` | All 5 built-in, zero-alloc |
| Zero-allocation streaming decode | Borrows `&str`/`&[u8]`, allocates containers/offsets | Proven `@budget(max_heap_allocs: 0)` for D-Bus & GVariant streaming |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes (`default-features = false`) | Yes (`caps: []`, `0 unsafe`) |

## Quick Usage

### Zero-Allocation D-Bus Streaming Read (`@budget(max_heap_allocs: 0)`)

```blood
@budget(max_heap_allocs: 0)
pub fn read_unit_pid(wire: [u8]) -> u32 fails { zvariant_dbus.WireError } {
    let r: zvariant_dbus.DbusReader = zvariant_dbus.DbusReader.new(.Little)
    r.begin_struct(wire)?
    let _name: zvariant_dbus.ByteSpan = r.read_str_span(wire)?
    r.read_u32(wire)?
}
```

### Dynamic D-Bus & GVariant Round-Trip

```blood
let props: zvariant_dbus.Value = .Dict {
    key_sig: "s",
    val_sig: "v",
    entries: [
        zvariant_dbus.DictEntry.new(.Str("Active"), zvariant_dbus.Value.variant(.Bool(true))),
        zvariant_dbus.DictEntry.new(.Str("Path"), zvariant_dbus.Value.variant(.ObjectPath("/org/freedesktop/DBus"))),
    ],
}
let dbus_wire: Vec<u8> = zvariant_dbus.to_dbus_bytes(props, .Little)?
let back_dbus: zvariant_dbus.Value = zvariant_dbus.from_dbus_bytes(dbus_wire.view_of(), "a{sv}", .Little)?

let gv_wire: Vec<u8> = zvariant_dbus.encode_gvariant_value(props, .Little)?
let back_gv: zvariant_dbus.Value = zvariant_dbus.decode_gvariant_value(gv_wire.view_of(), "a{sv}", .Little)?
```

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
