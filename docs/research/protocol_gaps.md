# Protocol Gaps

Tracked gaps in the KM003C protocol research. The main
[Protocol Reference](../protocol_reference.md) contains interoperable behavior;
this page records confirmed but incomplete areas and hypotheses that still need
evidence.

## Application Protocol

| Area | Evidence | What Is Known | Missing Work |
|------|----------|---------------|--------------|
| EnablePdMonitor (`0x10`) | V1.9.9 dispatcher `0x0004ec88`; captures | Sets the monitor flag (status icon), flushes the PD event ring (attribute 1) or selects a UFCS mode (≥2); a repeated Enable is rejected; capture runs without it | Confirm the flush on hardware |
| DisablePdMonitor (`0x11`) | V1.9.9 `0x0004ecac` | Clears the flag; UFCS mode back to 5 | None |
| Commands `0x48` / `0x4D` | V1.9.9 `handle_settings_batch` (0x00042df4) | Nested operations mutate settings; language, uncalibrated flag, brightness, orientation, device mode, selected page, and LogMetadata append are identified; `0x4D` requires auth level 2 | Name the remaining bitfields and capture safe read/write exchanges |
| Command `0x4B` | V1.9.9 `0x0004ed64`, flash read `0x000094e0` | External-flash read at offset + `0x98000000` (QSPI XIP) | Capture an exchange |
| Attribute `0x0020` | V1.9.9 firmware plus framed empty, active, connect/disconnect, and chained hardware responses | Two length-prefixed queues; Type-C states `0x00..0x24`, protocol disabled state `0x00`, receive marker `0x82`, and extended chunk-request marker `0x83` are identified; Type-C states follow the firmware's pointer table (`0x25` = Cable Cross); protocol states `0x00`-`0x3A` likely follow FUSB30x `PolicyState_t` | Confirm protocol state names (`0x3B`-`0x8A` diverge from FUSB30x), capture `0x83`, and compare other firmware versions |
| Attribute `0x0040` | V1.9.9 `TASK_UFCS`, RX/TX producers, and `handle_get_data` | UFCS measurement preamble and variable RX/TX/state event stream | Name four measurements, map all event kinds, and confirm in framed USB traffic |
| Attribute `0x0004` | Vendor naming and host UI; V1.9.9 `handle_get_data`; 2.0.7 hardware | Not implemented: no handler, StartGraph accepts rate indexes 0-3 only, and alone it gets an empty reply | Check other firmware versions if one ever offers 10 kSPS |
| Status record events 4, 5, 6 | V1.9.9 call sites; a 2.0.7 recording with injected faults | Hard Reset, Cable Reset, transmit retry `0x96` and receive errors 1-8 are named; received Hard Reset (`05 … 04`) and Cable Reset (`05 … 05`) are confirmed in data | Capture `0x96` and a receive error; find why a sniffed frame with a bad CRC is logged as a normal message |
| ADC status word (payload offset 36) | V1.9.9 rate setter and reply builder | Constant `0x8000` sentinel | Only direct references and accessor callers were searched; a register-held pointer could still write it |

Settings (`0x0008`) is confirmed to concatenate independently checksummed
96-byte and 84-byte firmware structures. Its storage boundaries, calibration
arrays, checksums, and several bitfield locations are known, but most
user-facing names still need independent confirmation. The public library now
uses a lossless read-only wrapper: it validates both CRCs, exposes only the
confirmed fields semantically, and preserves everything else as raw block
data. LogMetadata (`0x0200`) is verified as a catalog of 48-byte entries, and
settings operation `0x28` appends records to that same catalog. Its fields
are now identified from the V1.9.9 recorder (completion marker, interval in
seconds, sample limit); bytes `0x16` and `0x28`-`0x2F` are never written by
V1.9.9. Settings-A's recorder fields, display timeouts and theme are
identified too; settings-B bits 13 and 17-21 still have unresolved readers.

Firmware versions: the layout change between 1.9.9 and 2.0.0 is checked on
eight releases ([Firmware Versions](../firmware/versions.md)). Open: the
Windows-app 2.0.0 (2025.2.20) build, 2.0.8, hardware revisions other than 2.1,
the meaning of ADC bytes 39-41 on 2.x, the SOP' record rewriting, the
`pd+0 = 5` status gate, and the CDC push mode.

Closed with firmware evidence (see the Protocol Reference):

- the device tick is 1 kHz (192 MHz / 1000);
- the 45 ms backward AdcQueue step is the ring-buffer repeat;
- bit 6 of PD record flags marks what the meter sent, confirmed with a raw
  eMarker-mode capture;
- `temp_raw = -32768` means not measured;
- unserved GetData bits leave `next = 1` on the last packet (hardware, 2.0.7).

## Bootloader and Firmware Update

The successful update flow, 64-byte descriptor, synchronous erase, raw AES
blocks, independent reply IDs, CRC check and final metadata patch are documented
in [km003c-firmware](https://github.com/okhsunrog/km003c-firmware), alongside
the partial loader dump, selected decompiler exports and hardware evidence. The
[updater implementation snapshot](../firmware/updater_implementation.md) also
records a completed HW 2.1 cycle from original 1.9.9 to 2.0.7 and back, with
full installed-image readback and an unchanged acquired bootloader extent.

Remaining work:

- Acquire the missing initial vector word `[0,4)` through a validated read path.
- Test recovery from interruption during erase, data writes and metadata commit.
- Test deliberate ACK loss on hardware; scripted host tests do not establish
  device-side duplicate/recovery behavior.
- Confirm behavior on other hardware/loader revisions and compatibility of older releases.

JumpDfu `0x09` is an application-side entry operation. It and GetFile `0x0d`
are not implemented cases in the acquired loader's dispatcher. Command names
in a host enum or arbitrary ciphertext bytes are not loader-command evidence.

## Offline Logs

- Identify the log deletion/clear command.
- Test MemoryRead transfer segmentation on HID and non-Linux host stacks.
- Determine whether the final eight LogMetadata bytes are always reserved.
- Decode the LogMetadata field at `0x10`; it changed from `0x0A00` during an
  active recording to `0x0A45` after finalization.

## Hardware and Firmware

Pin mapping, component identification, peripheral bring-up and remaining
hardware questions are maintained with the custom Rust firmware in
[km003c-firmware](https://github.com/okhsunrog/km003c-firmware).

## Evidence Required to Close a Gap

1. Preserve a request and response with source capture and frame numbers.
2. Separate framed protocol bytes from raw encrypted or file-transfer data.
3. Match transaction ID and command/attribute semantics where applicable.
4. Cross-check the relevant firmware or host handler.
5. Add a capture-backed regression test before promoting the behavior to the
   protocol reference.
