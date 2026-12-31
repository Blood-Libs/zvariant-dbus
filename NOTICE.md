# NOTICE

`zvariant_dbus` (`Blood-Libs/zvariant-dbus`) is an independent, clean-room pure Blood
implementation of the D-Bus Wire Format (Specification v0.27), GLib GVariant binary
serialization format, and D-Bus type signature & identifier validation.

## Upstream Reference Studied

- **Project:** `zvariant` (part of `dbus2/zbus` / `z-galaxy/zbus`)
- **Repository:** <https://github.com/dbus2/zbus>
- **Repository HEAD SHA studied:** `32a7c8cb1a48e575ebc24adad4822a6cf88c013c` (2026-12-31)
- **Rust crate studied & benchmarked:** `zvariant` `5.15.2` (crates.io, VCS SHA `a07f1a9cc1676d06da997ee43b2c92c143c8d5fc`) and `zvariant_utils` `4.2.1`
- **Original Author & Contributors:** Zeeshan Ali Khan (`zeeshanak@gnome.org`) and the `zbus` contributors
- **Original License:** MIT License

## Standards & Specifications Implemented

- **D-Bus Specification v0.27:** Type System, Marshaling (Little-Endian `'l'` & Big-Endian `'B'`),
  Message Protocol (16-byte fixed header + `a(yv)` header fields + 8-byte aligned body),
  and Valid Names (`ObjectPath`, `BusName`, `InterfaceName`, `MemberName`, `ErrorName`)
  <https://dbus.freedesktop.org/doc/dbus-specification.html>
- **GLib GVariant Serialization Specification:** Fixed-size vs. variable-size types,
  minimum-width Little-Endian framing offsets (`1`/`2`/`4`/`8` bytes), NUL-terminated
  strings, `[value][\0][signature]` variants, and `Maybe` (`mT`) containers
  <https://docs.gtk.org/glib/gvariant-specification-1.0.html>

This repository contains no code copied verbatim from `zvariant` or `zbus`; all Blood
source files are original implementations written to conform byte-for-byte with the
D-Bus and GVariant wire specifications and are licensed under the MIT License
(see `LICENSE`).
