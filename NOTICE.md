# Third-Party Notices and Specification References

`android_abxml` (`github:Blood-Libs/android-abxml`) is an independent clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies — compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Study References

### `abxml` (`SUPERAndroidAnalyzer/abxml-rs`)
- **Repository:** <https://github.com/SUPERAndroidAnalyzer/abxml-rs>
- **Version / Commit Studied:** `0.8.2` (`3140e59be09108265a7f0e214f071a34f970899c`)
- **Original Authors:** Guillem Nieto and Iban Eguia
- **Upstream License:** Dual-licensed under MIT License or Apache License, Version 2.0 (`MIT/Apache-2.0`)
- **Note:** `android_abxml` is an independent pure-Blood implementation inspired by the AXML and ARSC chunk architecture of `abxml-rs`, redesigned from the ground up around zero-allocation `@derive(Copy)` views and streaming iterators (`ChunkIter`, `StringPoolView`, `StringSpanIter`, `ResourceMapView`, `AxmlView`, `AxmlEventIter`, `AxmlAttrIter`, `ArscView`, `PackageView`, `TypeSpecView`, `TypeChunkView`, `TypeEntryIter`, `ResTableMapIter`), with full 2-byte UTF-8 and 4-byte UTF-16LE string length prefixes, CESU-8 surrogate decoding, O(1) indexed string pool access, sparse (`TYPE_FLAG_SPARSE`), `OFFSET16`, and compact (`ENTRY_FLAG_COMPACT`) ARSC support, cycle-safe reference resolution, and canonical AXML/ARSC writers (`AxmlWriter`, `ArscWriter`, `AbxmlWriter`).

### `apk-info-axml` (`delvinru/apk-info`)
- **Repository:** <https://github.com/delvinru/apk-info>
- **Version Studied:** `1.1.2`
- **Original Author:** Alexey (`delvinru`) and contributors
- **Upstream License:** Apache License, Version 2.0 (`Apache-2.0`)
- **Note:** Cross-checked for modern Android 16+ `ResTable_type` flags (`TYPE_FLAG_SPARSE`, `TYPE_FLAG_OFFSET16`), `ResTable_entry::FLAG_COMPACT`, 64-byte `ResTable_config` layout, and BCP-47 packed locale decoding.

## Open Specifications Implemented

- **Android Open Source Project (AOSP) `ResourceTypes.h`** (`frameworks/base/libs/androidfw/include/androidfw/ResourceTypes.h`, Apache-2.0):
  - `ResChunk_header` (`0x0000`..`0x0206`)
  - `ResStringPool_header` (`RES_STRING_POOL_TYPE = 0x0001`), UTF-8 (`UTF8_FLAG = 0x0100`) and UTF-16LE encodings, `SORTED_FLAG = 0x0001`, and `ResStringPool_span` style arrays
  - `Res_value` (`TYPE_NULL`, `TYPE_REFERENCE`, `TYPE_ATTRIBUTE`, `TYPE_STRING`, `TYPE_FLOAT`, `TYPE_DIMENSION`, `TYPE_FRACTION`, `TYPE_DYNAMIC_REFERENCE`, `TYPE_DYNAMIC_ATTRIBUTE`, `TYPE_INT_DEC`, `TYPE_INT_HEX`, `TYPE_INT_BOOLEAN`, `TYPE_INT_COLOR_ARGB8/RGB8/ARGB4/RGB4`) and 24-bit complex fixed-point radices (`23p0`, `16p7`, `8p15`, `0p23`)
  - Android Binary XML (`RES_XML_TYPE = 0x0003`, `RES_XML_RESOURCE_MAP_TYPE = 0x0180`, `START/END_NAMESPACE`, `START/END_ELEMENT`, `CDATA`)
  - Android Compiled Resource Table (`RES_TABLE_TYPE = 0x0002`, `RES_TABLE_PACKAGE_TYPE = 0x0200`, `RES_TABLE_TYPE_SPEC_TYPE = 0x0202`, `RES_TABLE_TYPE_TYPE = 0x0201`, 64-byte `ResTable_config`, simple, compact, and complex/bag `ResTable_map_entry` entries)
