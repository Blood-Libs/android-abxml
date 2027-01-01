# `android_abxml`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/android-abxml/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/android-abxml/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/android-abxml@v0.1.0 --name android_abxml`
> **Docs & Benchmarks:** [blood-libs.github.io/android-abxml/](https://blood-libs.github.io/android-abxml/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.678 ms | 1.195 ms | **Blood 1.76× faster** |
| WASM32 `Oz` gz | 35.5 KiB | 96.9 KiB | -63% |
| Native ELF / RSS | 214.1 KiB / 1920 KiB | 720.2 KiB / 2928 KiB | -70% ELF |
| LLVM Tests | 38/38 passed (1.14s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` zero-allocation binary codec and canonical writer for the Android AOSP compiled resource formats: **Android Binary XML (`AXML`, `AndroidManifest.xml`, `res/layout/*.xml`)** and **Android Compiled Resource Tables (`resources.arsc`)**.

- **100% Pure:** `caps: []`, `0 unsafe`, zero external dependencies (Blood `std` only), zero disk or network I/O.
- **Portable:** compiles identically to native LLVM (`x86_64` / `arm64`), the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation views & iterators:** `@derive(Copy)` `ChunkIter`, `StringPoolView`, `StringEntryView`, `StringSpanIter`, `ResourceMapView`, `AxmlView`, `AxmlEventIter`, `AxmlAttrIter`, `ArscView`, `PackageView`, `TypeSpecView`, `TypeChunkView`, `TypeEntryIter`, `ResTableMapIter`, and stack-buffered `decode_into` / `format_scalar_into` / `format_resource_name_into` — all proven `@budget(max_heap_allocs: 0)` in the Blood BIR VM (including on a 251 KiB multi-document APK resource bundle).

## Installation

Add to `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "android_abxml"
            source: .Git { url: "https://github.com/Blood-Libs/android-abxml.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

## Quick Start

### Stream-parse an AXML document (zero heap allocations)

```blood
let axml: android_abxml.AxmlView = android_abxml.AxmlView.open(manifest_bytes)?
let pool: android_abxml.StringPoolView = axml.strings()
let ev_it: android_abxml.AxmlEventIter = axml.events()
let name_buf: [u8; 256] = [0u8; 256]

loop {
    let .Some(ev) = ev_it.next()? else { break }
    if ev is .StartElement(el) {
        let n: u64 = pool.string_at(el.name_idx)?.decode_into(mut name_buf[0u64..256u64])?
        let ait: android_abxml.AxmlAttrIter = el.attributes()
        loop {
            let .Some(attr) = ait.next() else { break }
            let _ = attr.value.kind()
        }
    }
}
```

### Reconstruct readable XML with `resources.arsc` reference resolution

```blood
let arsc: android_abxml.ArscView = android_abxml.ArscView.open(arsc_bytes)?
let xml_text: str = android_abxml.axml_to_xml_with_arsc(manifest_bytes, arsc)?

// Direct resource lookup by 32-bit ID (0xPPTTEEEE):
let app_label: Option<str> = arsc.resource_value_str(0x7f01_0000u32)?
let res_name: Option<str> = arsc.resource_name(0x7f01_0000u32)?
```

### Build canonical AXML and `resources.arsc` binaries (`AbxmlWriter`)

```blood
let w: android_abxml.AxmlWriter = android_abxml.AbxmlWriter.axml()
w.register_resource_id("versionCode", 0x0101_021bu32)
w.start_namespace("android", android_abxml.ANDROID_NAMESPACE_URI, 1u32)
w.start_element(.None, "manifest", [
    android_abxml.AxmlAttrSpec {
        ns_uri: .Some(android_abxml.ANDROID_NAMESPACE_URI),
        name: "versionCode",
        value: .IntDec(42i32),
    },
    android_abxml.AxmlAttrSpec {
        ns_uri: .None,
        name: "package",
        value: .String("com.example.demoapp"),
    },
], 2u32)
w.end_element(.None, "manifest", 3u32)
w.end_namespace("android", android_abxml.ANDROID_NAMESPACE_URI, 3u32)
let axml_bytes: Vec<u8> = w.finish()?
```

## Feature & Parity Coverage

| Feature | `abxml` `0.8.2` | `android_abxml` `v0.1.0` | Notes |
|---|:---:|:---:|---|
| `ResChunk_header` (`0x0000`..`0x0206`) & bounded `ChunkIter` | Yes | Yes (0 alloc) | Overflow-safe bounds, monotonic cursor |
| `RES_STRING_POOL_TYPE` UTF-8 (1–2B char/byte len + CESU-8) | Partial | Yes (0 alloc) | Fixes >127B length decoding & O(1) lookup |
| `RES_STRING_POOL_TYPE` UTF-16LE (2–4B len + surrogate pairs) | Partial | Yes (0 alloc) | ASCII fast path + >32,767 unit fixup |
| `ResStringPool_span` style spans (`style_count > 0`) | No | Yes (0 alloc) | Full `StringSpanIter` + writer support |
| `RES_XML_RESOURCE_MAP_TYPE` (`0x0180`) | Yes | Yes (0 alloc) | O(1) indexed + reverse `find_index` |
| AXML `Start/EndNamespace`, `Start/EndElement`, `CData` | Yes | Yes (0 alloc) | Streaming `AxmlEventIter` & `AxmlAttrIter` |
| All 16 `Res_value` types (null, ref, attr, str, float, dim, frac, dec, hex, bool, ARGB8/RGB8/ARGB4/RGB4) | Partial | Yes (0 alloc) | All 4 complex radices & signed 24-bit mantissas |
| `axml_to_xml` & `axml_to_xml_with_arsc` | Yes | Yes | Escaped XML 1.0 with namespace prefixes & `@type/key` resolution |
| `resources.arsc` (`Package`, `TypeSpec`, `Type`, `ResTable_config` 64B) | Partial | Yes (0 alloc) | Dense 32-bit, `OFFSET16`, `SPARSE` (binary search), `FLAG_COMPACT` |
| Simple & complex/bag `ResTable_map_entry` + `resolve_resource_id` | Yes | Yes (0 alloc) | Cycle-protected chained reference resolution |
| Canonical round-trip writers (`AxmlWriter`, `ArscWriter`, `AbxmlWriter`) | Partial | Yes | UTF-8 & UTF-16LE, dense & sparse ARSC, style spans |
| Embedded Android framework `resources.arsc` (30 MiB) | Yes | No (by design) | Caller passes any `ArscView`; keeps WASM32 minimal |
| ZIP/APK container extraction | Optional (`zip`) | Out of scope | Pure resource codec; combine with `zip` package |

## Known Limitations

- **No bundled Android framework `resources.arsc`:** Unlike `abxml-rs` (which embeds a 30 MiB framework table), `android_abxml` keeps its binary footprint minimal and resolves framework IDs (`0x01xxxxxx`) only when a framework `ArscView` is supplied by the caller.
- **Framework manifest enum/flag tables:** Numeric `TYPE_INT_DEC` / `TYPE_INT_HEX` attribute values are formatted numerically (`42`, `0x000000ff`) rather than mapped through a hardcoded `attrs_manifest.xml` enum dictionary.
- **ZIP/APK extraction:** Decoding `.apk` containers is intentionally decoupled so `android_abxml` stays `caps: []` with zero external dependencies.

## Verification

- `blood check` — clean (`ok: check`)
- `blood test --engine vm` — `38/38` tests pass (`failed=0`, `refused=0`), including `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, full prefix-truncation checks, and zero-trap fuzzing
- `blood lint` — `0 lint findings`

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `apk-info-axml` 1.1.2 + `apk-info-xml` 1.1.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`16626730273231732949`), ABBA interleaving, and `5×` liveness gates. Full harness and all 246 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 240-android-abxml Benchmark Workload (Android Binary XML `AXML` + `resources.arsc`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.678 ms/call | 1.195 ms/call | **Blood 1.76× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1920 KiB | 2928 KiB | -34% |
| **Native ELF binary** (stripped release) | 214.1 KiB | 720.2 KiB | -70% |
| **Release build time** (cold) | 2.9s | 7.5s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.859 ms/call | 1.521 ms/call | **Blood 1.77× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 82.3 KiB / **39.6 KiB** | 315.8 KiB / 101.5 KiB | -61% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 57.6 KiB / **35.5 KiB** | 287.4 KiB / 96.9 KiB | -63% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=38 executed=38 passed=38 failed=0 skipped=0 refused=0` (1.14s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.76× faster natively** (`0.678 ms` vs `1.195 ms`) and **Blood is 1.77× faster in WASM32** (-63% `Oz` gz), with `0 unsafe`, `caps: []`, -70% native ELF, and -34% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** ([LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for upstream attributions (`SUPERAndroidAnalyzer/abxml-rs`, `delvinru/apk-info`, and AOSP `ResourceTypes.h`).
