# km003c-lib Implementation Status

This matrix compares the protocol documented in this repository with the Rust
implementation in the pinned `km003c` 0.4.0 package. “Raw” means framing is
preserved but no typed semantic structure is exposed yet.

| Protocol Area | Rust Library | Python Bindings | Notes |
|---------------|--------------|-----------------|-------|
| Control/Data/extended headers | Implemented | Implemented | Includes chained PutData and typed correlation |
| ADC (`0x0001`) | Implemented | Implemented | Typed `uom` quantities in Rust |
| AdcQueue (`0x0002`) | Implemented | Implemented | Four rates, rate-dependent auxiliary units; `sequence`/`marker` are the low/high halves of the 32-bit device time (`timestamp_ms()` from km003c-rs #69) |
| PD 12-byte measurements | Implemented | Implemented | One layout/type for standalone, chained, and event preamble measurements |
| PD event stream framing | Implemented | Implemented | Connect/disconnect with CC line and raw PD wire frames; full 32-bit status-record timestamps from km003c-rs #69 |
| USB PD semantic decoding | Optional `usbpd` feature | Raw PD wire data | Shared typed decoder is used by km003c-egui and the CLI; Python receives SOP + wire bytes, read through `km003c_analysis.helpers.iter_pd_messages`, and decodes them with `usbpdpy.PdDecoder` (0.4), which resolves Requests and reassembles chunked EPR_Source_Capabilities |
| Settings (`0x0008`) | Implemented | Confirmed fields plus lossless raw data | Validates both CRCs; typed access is limited to firmware-confirmed fields and unknown bytes remain preserved |
| LogMetadata (`0x0200`) | Implemented | Raw | Parses empty, single-entry, and multi-entry catalogs |
| MemoryRead (`0x44`) | Implemented | Implemented | Rust validates confirmation and collects multi-transfer ciphertext; `km003c_analysis.device` re-exports the binding helpers |
| Offline log workflow | Implemented | Research script | Typed `uom` samples, per-entry offsets, CSV/JSON CLI export |
| StreamingAuth level 1 (`0x4C`) | Implemented | Implemented | HardwareID-based AdcQueue authentication |
| Authentication level 2 | Implemented | Packet building and response parsing | Preferred/fallback credential selection, `0x0205` response, and post-auth AdcQueue were verified on V1.9.9 hardware |
| Enable/Disable PD monitor | Implemented | Implemented | Exact device-side effect remains unknown |
| PD state trace (`0x0020`) | Implemented | Implemented | Typed V1.9.9 Type-C states and confirmed receive markers; unknown protocol-engine states remain lossless; empty, full, zero-count, connect/disconnect, and chained responses are capture-backed |
| UFCS trace (`0x0040`) | Not implemented | Not implemented | Record layout and producers are firmware-derived, not confirmed in framed captures |
| Flash write / command `0x4B` / settings writes `0x48` / `0x4D` | Not implemented | Not implemented | Nested settings layout is firmware-confirmed, but writes remain research-only until safe semantics and hardware behavior are confirmed |
| Bootloader/firmware update | Not implemented | Not implemented | Separate protocol flow |
| CDC transport | Not implemented | Not implemented | Rust supports vendor bulk and HID interfaces |

The protocol reference is intentionally broader than the library. A documented
firmware capability is not considered implemented until the public API can
construct or parse it and a capture-backed or hardware test covers the path.

The bootloader row describes this repository's pinned package, not the current
`km003c-rs` source tree. A later source snapshot includes experimental firmware
APIs and a hardware-verified update/rollback cycle; see the imported
[updater documentation](firmware/updater_implementation.md) and
[km003c-firmware](https://github.com/okhsunrog/km003c-firmware) for device-side
bootloader analysis. This research update
does not change the pinned dependency.

See [Protocol Gaps](research/protocol_gaps.md) for the unresolved research
items and [Protocol Reference](protocol_reference.md) for the wire format.
