# KM003C Protocol Reference

Application-layer protocol reference for the ChargerLAB POWER-Z KM003C.

Firmware-derived statements in this document come from reverse engineering the
decrypted KM003C V1.9.9 image `KM003C_V1.9.9_key0_ecb.bin` (SHA-256
`9ce6125da454585fde1b5744018f94edc697a23941292cbf55d2a411d4df7517`).
They describe that firmware version specifically; behavior in other releases
must be confirmed independently. Capture-derived statements are not limited to
that image unless explicitly noted.

For USB transport details (descriptors, endpoints), see [USB Transport](usb_transport.md).
For library coverage, see [Implementation Status](implementation_status.md).
For the separate DFU/update flow and its different reply-ID semantics, see
the [updater protocol snapshot](firmware/updater_implementation.md). Detailed
loader implementation and recovery analysis are maintained in
[km003c-firmware](https://github.com/okhsunrog/km003c-firmware).

---

## Table of Contents

1. [Overview](#overview)
2. [Packet Headers](#packet-headers)
3. [Commands](#commands)
4. [Attributes](#attributes)
5. [Data Structures](#data-structures)
6. [Cryptography](#cryptography)
7. [Communication Patterns](#communication-patterns)
8. [Response Types](#response-types)

---

## Overview

The KM003C uses a vendor-specific protocol over USB bulk transfers on Interface 0 (endpoints 0x01 OUT, 0x81 IN).

### Key Characteristics

- **Framed message size**: 4 bytes and up; large MemoryRead data is unframed ciphertext
- **Byte order**: Little-endian throughout
- **Transaction ID**: 8-bit rolling counter (0-255)
- **Timeout**: 2 seconds recommended

### Evidence Labels

- **Observed:** present directly in USB captures or decrypted device data.
- **Derived:** consistently inferred from multiple observations, such as units from timing deltas.
- **Hypothesis:** plausible but not yet confirmed; do not rely on it for interoperability.

### Protocol Layers

```text
┌─────────────────────────────────────┐
│  Application (this document)        │
│  Commands, Attributes, Data         │
├─────────────────────────────────────┤
│  USB Bulk Transport                 │
│  See usb_transport.md               │
└─────────────────────────────────────┘
```

---

## Packet Headers

All packets start with a 4-byte header. The header format depends on packet type.

### Control Header (Commands/Responses)

Used by: Connect, Disconnect, Accept, Reject, GetData, StartGraph, StopGraph, etc.

```text
Byte 0: [type:7][reserved:1]
Byte 1: [transaction_id:8]
Byte 2-3: [unused:1][attribute:15]  (little-endian)
```

| Field | Bits | Description |
|-------|------|-------------|
| type | 0-6 | Command type (0x02, 0x0C, etc.) |
| reserved | 7 | Vendor-specific flag (usually 0) |
| transaction_id | 8-15 | Rolling counter, response matches request |
| attribute | 17-31 | Attribute mask or parameter |

**Bit Layout (32-bit little-endian):**

```text
 31  30  29  28  27  26  25  24  23  22  21  20  19  18  17  16  15  14  13  12  11  10   9   8   7   6   5   4   3   2   1   0
├───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┼───┼───┴───┴───┴───┴───┴───┴───┴───┼───┼───┴───┴───┴───┴───┴───┴───┤
│              attribute (15 bits)                          │ u │      transaction_id (8)       │ r │        type (7 bits)      │
└───────────────────────────────────────────────────────────┴───┴───────────────────────────────┴───┴───────────────────────────┘
```

### Data Header (PutData)

Used by: PutData (0x41) responses containing measurement data.

```text
Byte 0: [type:7][reserved:1]
Byte 1: [transaction_id:8]
Byte 2-3: [unused:6][obj_count_words:10]  (little-endian)
```

| Field | Bits | Description |
|-------|------|-------------|
| type | 0-6 | Always 0x41 (PutData) |
| reserved | 7 | Observed as 0 in PutData captures; semantics are command-specific/unknown |
| transaction_id | 8-15 | Matches request ID |
| obj_count_words | 22-31 | Opaque count; captured non-empty packets use `packet_len / 4 - 3` |

`obj_count_words` is not needed to delimit logical packets: use each extended
header's `size` and `next` fields. Empty PutData responses use a zero count.

### Extended Header (Logical Packets)

Within PutData, each logical packet has a 4-byte extended header:

```text
Bits 0-14:  attribute (15 bits) - ADC=1, AdcQueue=2, Settings=8, PdPacket=16
Bit 15:     next (1 = more packets follow, 0 = last packet)
Bits 16-21: chunk (6 bits) - AdcQueue uses it as the sample count
Bits 22-31: size (10 bits) - payload size in bytes
```

**Example PutData with chained logical packets:**

```text
[Main Header 4B][Ext Header 4B][Payload N bytes][Ext Header 4B][Payload M bytes]...
                └─ next=1 ─────────────────────┘└─ next=0 (last) ─────────────┘
```

---

## Commands

### Command Summary Table

| Hex | Name | Direction | Parameter | Description |
|-----|------|-----------|-----------|-------------|
| 0x02 | Connect | OUT→IN | 0x0000 | Start session |
| 0x03 | Disconnect | OUT→IN | 0x0000 | End session |
| 0x05 | Accept | IN | 0x0000 | Command acknowledged |
| 0x06 | Reject | IN | varies | Command rejected |
| 0x0C | GetData | OUT→IN | mask | Request data by attribute mask |
| 0x0E | StartGraph | OUT→IN | rate | Start streaming (rate: 0-3) |
| 0x0F | StopGraph | OUT→IN | 0x0000 | Stop streaming |
| 0x10 | EnablePdMonitor | OUT→IN | 0x0001 | Enable PD sniffer (purpose unclear, optional) |
| 0x11 | DisablePdMonitor | OUT→IN | 0x0000 | Disable PD sniffer (purpose unclear, optional) |
| 0x41 | PutData | IN | varies | Data response |
| 0x44 | MemoryRead | OUT→IN | raw word `01 01` | Read device memory |
| 0x4C | StreamingAuth | OUT→IN | raw word `00 02` | Enable streaming features |

MemoryRead and StreamingAuth use special raw 16-bit header words. Do not pass
`0x0101` or `0x0200` through the ordinary shifted control-header attribute encoder.

### Command Details

#### Connect (0x02)

Starts a communication session.

```text
Request:  02 TID 00 00
Response: 05 TID 00 00 (Accept)
```

#### Disconnect (0x03)

Ends the session.

```text
Request:  03 TID 00 00
Response: 05 TID 00 00 (Accept)
```

#### GetData (0x0C)

Requests data by attribute mask. Multiple attributes can be combined with bitwise OR.

```text
Request:  0C TID [attr_lo] [attr_hi]
Response: 41 TID ... (PutData with requested data)
```

**Attribute mask encoding** (bytes 2-3, little-endian, shifted):

| Mask | Bytes | Requests |
|------|-------|----------|
| 0x0001 | `02 00` | ADC |
| 0x0002 | `04 00` | AdcQueue |
| 0x0008 | `10 00` | Settings |
| 0x0010 | `20 00` | PdPacket |
| 0x0020 | `40 00` | PD state trace |
| 0x0011 | `22 00` | ADC + PdPacket |
| 0x0200 | `00 04` | LogMetadata |

**Note:** The attribute is in bits 17-31, so value N appears as `(N << 1)` in byte 2.

Without StreamingAuth the firmware serves only the bits in `0x19` (1.x) or
`0x7f` (2.0.0 and later): ADC, Settings and PdPacket on 1.x, plus AdcQueue,
PdTrace and UFCS on 2.x. See [Firmware Versions](firmware/versions.md).

**Bits the firmware does not serve (observed, firmware 2.0.7):** the reply
omits them, but the last logical packet it does send keeps `next = 1` with no
bytes after it. Masks `0x0005`, `0x0101`, `0x0401`, `0x1001` and `0x4001` each
return one ADC packet flagged `next = 1`; `0x0015` flags the PD packet. A mask
of only `0x0004` returns a bare PutData header with no logical packets. A
parser should end the chain where the bytes end.

#### StartGraph (0x0E)

Starts AdcQueue streaming at specified sample rate.

```text
Request:  0E TID [rate_index << 1] 00
Response: 05 TID 00 00 (Accept)
```

The logical rate index is stored in the header's 15-bit `attribute` field. Because
that field begins at bit 17, its value appears shifted left by one in wire byte 2.

| Logical Rate Index | Wire Byte 2 | Sample Rate |
|--------------------|-------------|-------------|
| 0 | 0x00 | 2 SPS |
| 1 | 0x02 | 10 SPS |
| 2 | 0x04 | 50 SPS |
| 3 | 0x06 | 1000 SPS |

V1.9.9 masks the index to two bits before calling its rate setter (file offset
`0x0001436c`, which also rejects anything above 3), so index 4 selects 2 SPS.
The per-index rate table at file offset `0x00051df8` is {2, 10, 50, 1000}; no
10 kSPS mode exists.

APIs that construct the bitfield header, including Python's
`km003c.create_packet()`, take the logical index and perform this encoding
automatically.

**Prerequisite:** StreamingAuth (0x4C) must be sent first.

#### StopGraph (0x0F)

Stops AdcQueue streaming.

```text
Request:  0F TID 00 00
Response: 05 TID 00 00 (Accept)
```

#### EnablePdMonitor (0x10)

Sets the PD monitor session flag and discards buffered PD events. It does not
switch capture on: the record writers (`0x0000b418`, `0x0000b548`) run
regardless and only drop the oldest records when the 252-byte ring is full.

```text
Request:  10 TID 02 00
Response: 05 TID 00 00 (Accept)
```

**Firmware-derived (V1.9.9), dispatcher `0x0004ec88`:**

- Rejects (0x06) when session flag bit 4 (RAM `0x20003cd6`) is already set,
  so a second Enable needs a Disable first. Connect (0x02) clears the flag.
- Attribute 0 is rejected. Otherwise bit 4 and a "changed" bit are set
  (`0x0004ea16`).
- Attribute 1, the only value Mtools sends, calls `0x0000653c` and
  `0x00002024`. The latter zeroes both PD ring indexes, so events buffered
  before Enable are lost.
- Attribute ≥ 2 goes to the UFCS object (`0x0004a424`): it stores the
  attribute, restarts the UFCS engine if it changed and resets the UFCS trace.
- The only other reader of bit 4 is the UI status task (`0x000482ec`), which
  shows an icon on the meter.

In the captures Enable is always Accepted and always precedes PdPacket
polling, so the flush has no data confirmation yet.

#### DisablePdMonitor (0x11)

Clears the session flag (`0x0004e8ba`) and puts the UFCS object back in its
idle mode (`0x0004a412`). It neither stops capture nor clears the PD buffer.

```text
Request:  11 TID 00 00
Response: 05 TID 00 00 (Accept)
```

#### MemoryRead (0x44)

Reads data from device memory. Request payload is AES-128 ECB encrypted.

```text
Request:  44 TID 01 01 [32 bytes encrypted]
Response: C4 TID 01 01 [16-byte confirmation payload] + raw ciphertext transfers
```

See [Authentication](features/authentication.md) for full details.

#### StreamingAuth (0x4C)

Required before AdcQueue streaming. Device validates payload against HardwareID.

```text
Request:  4C TID 00 02 [32 bytes AES-encrypted]
Response: 4C 00 XX XX [32 bytes re-encrypted]
```

**Plaintext structure (32 bytes, before AES-128-ECB encryption):**

- Bytes 0-7: Timestamp (any value, not checked)
- Bytes 8-19: HardwareID (12 bytes from 0x40010450, **required**)
- Bytes 20-31: Padding (any value, not checked)

**Response attribute:**

- 0x0201: Auth failed (HardwareID mismatch) - AdcQueue returns empty
- 0x0203: Auth success - AdcQueue works

**Encryption key:** `Fa0b4tA25f4R038a`

See [Authentication](features/authentication.md) for full details.

---

## Attributes

### Attribute Summary

| Value | Hex | Name | Size | Description |
|-------|-----|------|------|-------------|
| 1 | 0x0001 | ADC | 44 bytes | Voltage, current, temperature |
| 2 | 0x0002 | AdcQueue | 20 bytes/sample | Streaming measurements |
| 8 | 0x0008 | Settings | 180 bytes | Device configuration |
| 16 | 0x0010 | PdPacket | Variable | PD status or events |
| 32 | 0x0020 | PdTrace | Derived from queue prefixes | Internal PD state and protocol trace queues |
| 512 | 0x0200 | LogMetadata | 0 or N × 48 bytes | Offline log catalog |

Attribute `0x0004` ("AdcQueue10K") is named in the vendor PC app, which also
shows a 10 kSPS button, but V1.9.9's `handle_get_data` has no branch for it and
neither the app nor the firmware implements it. On hardware it behaves like
any other unserved bit (see [GetData](#getdata-0x0c)).

### Attribute Bitmask Usage

For GetData requests, combine attributes with bitwise OR:

| Request | Mask | Response |
|---------|------|----------|
| ADC only | 0x0001 | 52 bytes (4+4+44) |
| ADC + PD | 0x0011 | 68 bytes (4+4+44+4+12) |
| ADC + AdcQueue | 0x0003 | Variable |

---

## Data Structures

### Device Timebase

Every device timestamp comes from one counter: a 64-bit millisecond uptime
tick at RAM `0x2001fd18`, advanced from the SysTick path while the RTOS kernel
runs and read by `get_uptime_ms` (file offset `0x0004a00c`). Each field carries
its low 32 bits:

| Field | Bits carried | Notes |
|-------|--------------|-------|
| PD measurement block `timestamp_ms` | 0-31 | Read when the response is built |
| PD message record timestamp | 0-31 | Written by `0x0000b39e` |
| PD status record timestamp | 0-31 | Same writer; see [PD Event Stream](#pd-event-stream) |
| AdcQueue sample `sequence` | 0-15 | Stored by the sample producer as one 32-bit word ... |
| AdcQueue sample `marker` | 16-31 | ... together with `sequence` |
| PdTrace timestamp | uptime / 1000 | Whole seconds |

**Firmware-derived (V1.9.9):** the AdcQueue producer (`0x00014180`) calls
`get_uptime_ms` and stores the result's low word at sample offset 0
(`0x000141ba str.w r0, [r7, r6, lsl 2]`); nothing resets the counter on
StartGraph. The PD record writer `0x0000b39e` and the measurement block
(`0x000429f2`) take the same value.

**Observed:** in a ten-minute capture from a phone charging through a meter
running firmware 2.0.7 for 9.4 hours (34 922 responses, 600 039 samples),
`(marker << 16) | sequence` of a response's last AdcQueue sample equals the
measurement block timestamp in 95 % of responses and is 1 ms lower in the
rest. Across all samples the joined time advances by exactly 1 ms at
1000 SPS, with a single 45 ms step backwards: repeated samples from the
AdcQueue ring (see [AdcQueue Sample](#adcqueue-sample-20-bytes)). A connect
record, read as a full u32, lands 2 ms before the measurement block of its
response.

**The tick is 1 kHz (firmware-derived, observed).** `0x00017fe4` sets the
SysTick reload to SystemCoreClock / the u64 at RAM `0x20011640` and calls
SysTick_Config (`0x0003f7be`). That variable is initialised data: the
scatter-load region for `0x20010000` (source `0x00072ac0`) decompresses it to
1000, and no code writes it. SystemCoreClock is set to 192 MHz at `0x0000220e`,
so the reload is 192 000, and the tick handler path (`0x0004a01a`) advances
the counter by 1. The phone capture shows 599 995 device ms against
599 986.4 host ms (+14 ppm). The AdcQueue steps (1, 20, 100, 500 at
1000/50/10/2 SPS) and the PdTrace division by 1000 agree.

A host can therefore place AdcQueue samples and PD events on one millisecond
axis without host timestamps. The 32-bit fields wrap after 49.7 days of uptime.

### ADC Payload (44 bytes)

Bytes 38-43 depend on the firmware: the table shows 1.x; on 2.0.0 and later
byte 38 holds only the rate index, byte 39 a value from I²C device 0x19, bytes
40-41 a capacity in permille and byte 42 `0xff`. See
[Firmware Versions](firmware/versions.md).

Returned with attribute 0x0001.

| Offset | Size | Type | Field | Unit |
|--------|------|------|-------|------|
| 0 | 4 | i32 | vbus_uV | Microvolts |
| 4 | 4 | i32 | ibus_uA | Microamps (signed) |
| 8 | 4 | i32 | vbus_avg_uV | Microvolts |
| 12 | 4 | i32 | ibus_avg_uA | Microamps |
| 16 | 4 | i32 | vbus_ori_avg_uV | Microvolts |
| 20 | 4 | i32 | ibus_ori_avg_uA | Microamps |
| 24 | 2 | i16 | temp_raw | See conversion below |
| 26 | 2 | u16 | vcc1_tenth_mV | 0.1 mV units |
| 28 | 2 | u16 | vcc2_tenth_mV | 0.1 mV units |
| 30 | 2 | u16 | vdp_tenth_mV | 0.1 mV units (D+) |
| 32 | 2 | u16 | vdm_tenth_mV | 0.1 mV units (D-) |
| 34 | 2 | u16 | vdd_tenth_mV | 0.1 mV units |
| 36 | 2 | u16 | status_word | Constant `0x8000` sentinel; never interpreted |
| 38 | 2 | u16 | cc2_avg_and_rate | Bits 0-1: AdcQueue rate index; bits 2-15: CC2 average in mV (`value & ~3`) |
| 40 | 2 | u16 | vdp_avg_mV | Millivolts |
| 42 | 2 | u16 | vdm_avg_mV | Millivolts |

**Bytes 36-39 (firmware-derived, observed):** the reply copies a firmware
structure; the u16 at offset 36 is a word the AdcQueue rate setter writes as
`0x8000`, and the firmware merges the two-bit rate index into the low bits of
the CC2 average at offset 38. In every recorded ADC reply byte 36 is `0x00`
and byte 37 `0x80`; the low bits of byte 38 read 3 after StartGraph at
1000 SPS, 2 at 50 SPS and 0 otherwise, and `value & ~3` tracks the
instantaneous CC2 voltage. Earlier readings of byte 36 as the rate index
always gave 0.

**Offset 36 (firmware-derived):** the only writer found of its source
(`0x200025ac`) is the AdcQueue rate setter (`0x00014402 strh 0x8000`), run at
boot and on every StartGraph, and the only reader is this reply. It overwrites
what would otherwise be the 50-scan CC1 average. Only direct references and
the accessor callers were searched, so "never written elsewhere" is very
likely rather than proven.

**Temperature conversion** (observed LSB = 1/128 °C = 7.8125 m°C):

```c
float temp_celsius(int16_t raw) {
    return raw / 128.0;
}
```

**`temp_raw = -32768` (`0x8000`) means not measured (firmware-derived,
observed).** The rate setter writes `0x8000` into the temperature field too,
and only the 2, 10 and 50 SPS paths update it (`0x00019eb6`). The reply reads
-256 °C throughout 1000 SPS streaming (85 of 85 recorded replies) and for up
to one sample period after a rate change (13 replies).

**Current direction:**

- Positive: USB female (input) → USB male (output)
- Negative: USB male (input) → USB female (output)

### AdcQueue Sample (20 bytes)

Returned with attribute 0x0002. Multiple samples per response.

| Offset | Size | Type | Field | Unit |
|--------|------|------|-------|------|
| 0 | 2 | u16 | sequence | Device time, bits 0-15 (ms) |
| 2 | 2 | u16 | marker | Device time, bits 16-31 (historical name) |
| 4 | 4 | i32 | vbus_uV | Microvolts |
| 8 | 4 | i32 | ibus_uA | Microamps (signed) |
| 12 | 2 | u16 | cc1_raw | 0.1 mV/count at 2 SPS; 1 mV/count at faster rates |
| 14 | 2 | u16 | cc2_raw | Rate-dependent units |
| 16 | 2 | u16 | vdp_raw | Rate-dependent units (D+) |
| 18 | 2 | u16 | vdm_raw | Rate-dependent units (D-) |

`(marker << 16) | sequence` is the sample's device time in milliseconds; see
[Device Timebase](#device-timebase). Expected steps are 500, 100, 20, and 1 ms
for 2, 10, 50, and 1000 SPS respectively. The `marker` values observed before
this was understood (`0x03`, `0x04`, `0x08`, `0x09`, `0x3B`, `0x3C`) are the
upper time bits of meters that had been on for a few minutes to about an hour.

**Note:** AdcQueue does NOT include temperature - request ADC periodically if needed.

**What a sample holds at each rate (firmware-derived, observed).** The
producer copies four u16 from a per-rate slot at `0x20002560 + 0x1a + 10·rate`
(`0x000141ca`–`0x00014216`):

| Rate | CC/D± content | Written at |
|------|---------------|------------|
| 0 (2 SPS) | 0.1 mV, average of 250 scans | `0x0001a090` |
| 1 (10 SPS) | mV, average of 50 scans | `0x0001a030` |
| 2 (50 SPS) | mV, latest scan | `0x00019f40` |
| 3 (1000 SPS) | mV, latest scan | `0x00019f42` |

VBUS and IBUS are likewise averaged at the slow rates (inferred: 250/50/10
conversions, `0x0a32fa >> 8·rate`, which implies a 2 ms loop). The AdcQueue to
ADC-reply CC1 ratio is 1.00 at 2 SPS and 0.100 at 10, 50 and 1000 SPS in the
recordings.

**Repeated samples (firmware-derived, observed).** Samples sit in a 64-slot
ring. When a poll drains it in the same millisecond a new sample is written,
the read index ends up one past the write index, and the next poll returns 63
samples starting from the oldest slot. In the phone capture, poll 27630
received 18 samples (34233378–34233395, the last stamped with the
measurement block's own millisecond); poll 27631 received 63 samples
(34233350–34233412), of which the first 46 are byte-identical repeats. Nothing
was lost. A host should drop every sample whose 32-bit time is at or before
the last one it accepted; a forward jump larger than the rate step is a real
overflow gap, which happens when polls are more than 63 samples apart.
Deduplicating on 63-sample replies is wrong, because a real overflow also
returns 63. A full ring could also produce a torn sample, since dequeue
returns a pointer that is copied afterwards.

See [AdcQueue](features/adcqueue.md) for streaming details.

### PD State Trace

Firmware 2.0.0 and later stamp records in milliseconds and use receive markers
`0x86`/`0x87`; the description below is 1.x (seconds, `0x82`/`0x83`). See
[Firmware Versions](firmware/versions.md).

Returned with attribute `0x0020`. This V1.9.9 interface drains two internal
trace queues: Type-C state transitions followed by protocol events.

```text
[state_bytes: u8]
[state_code: u8][uptime_seconds: u32 LE]...
[protocol_bytes: u8]
[protocol_code: u8][uptime_seconds: u32 LE]...
```

Each byte count is a multiple of five and each queue holds at most 40 records.
The logical-packet extended header reports size zero, so parsers must derive the
payload boundary from both queue prefixes. A zero top-level object count also
does not imply an empty response when USB payload bytes remain. Both behaviors
are confirmed by framed V1.9.9 hardware responses, including a chained
response. See [USB PD State Trace](features/pd_trace.md) for the Type-C state
table and capture evidence. The second queue contains internal protocol-engine
states plus these confirmed direct markers:

| Code | Meaning |
|------|---------|
| `0x00` | Protocol engine disabled/reset on Type-C detach |
| `0x82` | A received PD message or extended-message chunk was processed |
| `0x83` | A request for the next extended-message chunk was queued |

All other second-queue values must be preserved as firmware-specific unknown
states until independently named.

### Settings (180 bytes)

Returned with attribute 0x0008.

Firmware analysis shows that this payload is a byte-for-byte concatenation of
two independently persisted structures: settings-A (96 bytes) followed by
settings-B (84 bytes). Each block ends with its own checksum. This boundary is
important when comparing captures or attempting to decode fields.

| Offset | Size | Type | Field | Description |
|--------|------|------|-------|-------------|
| 0x00 | 4 | u32 | settings_a_flags | Several firmware-managed bitfields; see below |
| 0x04 | 2 | u16 | record_start_ma | Offline recording "Start rule": starts once IBUS exceeds it; 0 = off |
| 0x06 | 2 | u16 | record_stop_ma | "End rule": stops after 201 polls below it |
| 0x08 | 2 | u16 | record_max_samples | Recording stops at this many samples (default 10000) |
| 0x0A | 1 | u8 | record_letter | File-name letter `A`-`Z`; other values read as `A` |
| 0x0B | 1 | u8 | unused | Never written by V1.9.9 (`0xFF`) |
| 0x0C | 4 | u32 | record_data_offset | Where the last recording's data ended, rounded to 0x100, written at stop |
| 0x10 | 12 | i32[3] | unused | Never written by V1.9.9 (`-1`) |
| 0x1C | 20 | i32[5] | calibration_values_a | Written by privileged nested operation `0x0A` |
| 0x30 | 40 | u32[10] | calibration_values_b | Written in two five-value groups by operations `0x0B`-`0x0D` |
| 0x58 | 4 | i32 | calibration_adjustment | Firmware accepts a magnitude below 1000; persisted calibration loader clamps to roughly +/-499 |
| 0x5C | 4 | u32 | settings_a_checksum | Hardware CRC over bytes `0x00..0x5B` |
| 0x60 | 4 | u32 | settings_b_flags | Bits 2-3 are the saved AdcQueue sample rate; other bitfields are firmware-managed |
| 0x64 | 12 | bytes | unknown | Mostly zero in available captures; includes at least one persisted runtime selection |
| 0x70 | 64 | char[] | device_name | UTF-8, null-terminated |
| 0xB0 | 4 | u32 | settings_b_checksum | Hardware CRC over bytes `0x60..0xAF` |

Known settings-A flag fields are bit 0 (language selection), bit 2
(uncalibrated/calibration-required), bits 3-9 (display brightness percentage),
bits 10-11 (auto-dim timeout {off, 15, 30, 60 s}, table at image `0x6a5cc`;
dims to 10 %), bits 12-13 (screen-saver timeout {off, 30, 60, 120 s}, table at
`0x6a5dc`), bits 14-15 ({500, 1000, 2000, 5000} ms for a startup-path timer,
likely the splash duration), bits 16-18 (theme colour index into an
eight-entry RGB565 palette), bits 19-26 (offline recording interval in
seconds, default 10) and bit 27 (automatic screen rotation: at boot
`0x0003b692` and in the UI loop `0x0001f5aa` the orientation comes from the
accelerometer instead of settings-B bits 0-1; default 1). Bits 28-31 are never written. All settings-A accesses go through
accessors at `0x00045400`-`0x00045870`, with defaults at `0x00045608`. The nested settings command
has a dedicated setter for each. Firmware UI consumers confirm the first three
names: localization selects one of two string columns, startup displays
`Uncalibrated` for bit 2, and the brightness UI uses a 10-100 slider.

Known settings-B flag fields are bits 0-1, 2-3, 4-5, 6-9, 10-12, bit 13,
bits 14-16, and bits 17-21. V1.9.9 firmware uses bits 0-1 for screen
orientation and applies them through the LCD `0x36` address-mode command.
Bits 2-3 hold the AdcQueue sample rate the meter restores at boot
(`0x0003b6a8` passes them to the rate setter `0x0001436c`; the menu at
`0x00018544` cycles and saves them). Mtools's label "device mode" was a
misreading. Bits 6-9 persist the selected main UI
page. Firmware nested operations `0x14`-`0x17` write the first four fields
respectively.

**Example values:**

```text
settings_a_flags:   0xf8500161 (interval 10 s, dim and saver off, theme 0)
record thresholds:  start 0, stop 0 mA
record_max_samples: 10000
record_letter:      'A'
unused 0x10:        [-1, -1, -1]
calibration A:      [-6, -6, -6, -6, -6]
calibration B:      [1002221, 1002221, 1002221, 1002221, 1002221,
                     1002221, 1002221, 1002221, 1002221, 1002221]
calibration adjust: 94
settings_b_flags:   0x43 (sample rate index 0 in bits 2-3)
device_name:        "POWER-Z"
```

**Checksums:** Both fields are standard CRC-32/ISO-HDLC values (the same result
as Python's `zlib.crc32`). Settings-A covers bytes `0x00..0x5B`; settings-B
covers bytes `0x60..0xAF`. This matches both the firmware's hardware-CRC path
and recorded payloads. Firmware restores defaults when a stored block fails
validation. A read-only host may preserve the checksum fields as opaque values;
a writer must recompute them.

### PD Status (12 bytes)

Returned with attribute 0x0010 when size = 12.

| Offset | Size | Type | Field | Description |
|--------|------|------|-------|-------------|
| 0 | 4 | u32 | timestamp_ms | Monotonic device time in milliseconds |
| 4 | 2 | u16 | vbus_mV | VBUS voltage |
| 6 | 2 | i16 | ibus_mA | Signed IBUS current |
| 8 | 2 | u16 | cc1_mV | CC1 voltage |
| 10 | 2 | u16 | cc2_mV | CC2 voltage |

### PD Event Stream

Returned with attribute 0x0010 when size > 12.

**Structure:**

```text
[Preamble 12B][Event Header 6B][Wire N bytes][Event Header 6B][Wire M bytes]...
```

**Preamble (12 bytes):** Identical to the PD Status layout above.

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | timestamp_ms (u32) |
| 4 | 2 | vbus_mV |
| 6 | 2 | ibus_mA (signed) |
| 8 | 2 | cc1_mV |
| 10 | 2 | cc2_mV |

**Wrapped PD message header (6 bytes):**

| Offset | Size | Field |
|--------|------|-------|
| 0 | 1 | size_flag: bit 7 set; bit 6 = sent by the meter; bits 0-5 = 4·NDO + 7 |
| 1 | 4 | timestamp_ms (u32) |
| 5 | 1 | sop_type |

**Wire length:** `(size_flag & 0x3F) - 5`

**Bit 6 = the meter transmitted the message itself (firmware-derived,
observed).** The writer `0x0000b418(pd, header, data, tx, sop)` uses `0xC0`
when `tx` is non-zero, else `0x80`. The receive path (`0x0001ab9c`, in the PHY
task loop) passes 0 for every bus message it decodes. The transmit function
`0x00006614` passes 1, only for SOP, SOP' or SOP'' and only after the
"transmit done" wait succeeded; a failed send writes no record. In a `--raw`
capture of `km003c cable` with the meter's eMarker module running (firmware
2.0.7), all SOP' records the meter sent are `0xC0`: 75 VDM requests, among
them Discover Identity, 2 Get_Manufacturer_Info and 47 GoodCRCs. The cable's
replies, 118 of them (ACKs, Manufacturer_Info and GoodCRCs), are `0x80`. All
1 096 message records in the sniffing captures are `0x80`.

Status records (connection, disconnection and other firmware events) are a
message record without wire bytes:

| Offset | Size | Field |
|--------|------|-------|
| 0 | 1 | flag: `0x45` generated by the meter, `0x05` received from the bus (bit 7 clear, size bits 5) |
| 1 | 4 | timestamp_ms (u32) |
| 5 | 1 | code: `(x << 4) \| event` |

Bit 6 has the same meaning as in message records. The writer's call sites
(V1.9.9, firmware-derived; received Hard Reset and Cable Reset are confirmed
in a recording, see below):

| Site | Record | Meaning |
|------|--------|---------|
| `0x000064e4` / `0x0000652a` | `45 [ts] (cc<<4)\|1` or `\|2` | Connect / disconnect on CC1 or CC2 |
| `0x00006706` (transmit, sop 5) | `45 [ts] 04` | The meter sent Hard Reset |
| `0x000066ec` (transmit, sop 6) | `45 [ts] 05` | The meter sent Cable Reset |
| `0x0001ab22` | `45 [ts] 96` | The meter's message got no GoodCRC within 3 ticks; the retry counter (`[pd+0x18]` bits 1-2) is decremented and the send re-posted |
| `0x0001ac10` (receive returned 2) | `05 [ts] 04` | Hard Reset received |
| `0x0001ac2e` (receive returned 1) | `05 [ts] 05` | Cable Reset received |
| `0x0001ac3e` (receive returned < 0) | `05 [ts] (e<<4)\|6`, e = −ret | Receive error e |

**Observed (firmware 2.0.7, 28 V EPR contract, a Pinecil V2 sink with an
FUSB302B sending faults on purpose):**

- **Hard Reset.** The sink's Hard Reset appears as one record
  `05 [ts] 04`. VBUS falls from 27.9 V to 0 within about 300 ms and returns at
  5 V about 1.2 s after the reset. The source then sends Discover Identity on
  SOP' (the cable answers), and the contract comes back to 28 V about 2.3 s
  after the reset.
- **Cable Reset.** The ordered set written as FIFO tokens appears as
  `05 [ts] 05` three times, 1-2 ms apart. These are the PHY's automatic
  retries, since no GoodCRC follows.
- **Bad CRC is not reported.** A Get_Source_Cap sent with an inverted CRC is
  logged three times as an ordinary `0x87` message record (`87 00`), with no
  `0x66` error. The source acknowledged none of them, so they really were
  invalid. In this setup the meter does not drop or flag a sniffed frame
  whose CRC fails. Records are not proof that the frame was valid on the bus.

The PD receiver is software BMC decoding. Its "ROM" functions are copied to RAM
`0x1fff8000` from image `0x0006deb8`, and the receive function is at image
`0x0006e126`. It matches the 20-bit ordered set against `0xc9ce7`
(RST-1, RST-1, RST-1, RST-2: Hard Reset, returns 2) and `0x31f07` (RST-1,
Sync-1, RST-1, Sync-3: Cable Reset, returns 1). A table at `0x000525f8` maps
SOP, SOP', SOP'', SOP'_Debug and SOP''_Debug to 0-4. Receive errors:

| e | Code | Meaning |
|---|------|---------|
| 1 | `0x16` | Bad capture length |
| 2 | `0x26` | Preamble bit time out of range |
| 3 | `0x36` | No SOP* found |
| 4 | `0x46` | Unknown ordered set |
| 5 | `0x56` | Non-data symbol that is not EOP |
| 6 | `0x66` | CRC mismatch |
| 7 | `0x76` | Bad length |
| 8 | `0x86` | Ran out of samples |

For connect and disconnect the high nibble is the CC line the orientation
check selected (1 = CC1, 2 = CC2), so `0x11`/`0x12` are connect/disconnect on
CC1 and `0x21`/`0x22` on CC2. The eMarker capture above ends with
`45 45 d4 00 00 22`, a disconnect on CC2 generated by the meter.

**Firmware-derived (V1.9.9):** writer `0x0000b548(pd, local, event, x)` stores
the flag from its second argument (`movs r0, 5; cmp r7, 0; it ne; movs r0, 0x45`), the timestamp through `0x0000b39e`, and the code
as `(event & 0xf) | (x << 4)` (`0x0000b59e`–`0x0000b5ac`). Connect
(`0x000064e4`) and disconnect (`0x0000652a`) pass `x` from RAM `0x20004065`,
which the orientation logic in `0x0000b0c4` sets to 1 or 2 from the CC1/CC2
voltages the measurement block reports.

**Observed:** `0x11` connect frames show CC1 pulled up (1652 mV in
`orig_with_pd.13`, 1654 mV in `pd_capture_new.9`, 1723 mV with firmware
2.0.7), and a `0x21` frame shows CC2 at 1568 mV (`pd_epr0.9`). Reading bytes 1-3 as a 24-bit timestamp and byte 4
as reserved is wrong once uptime passes 2^24 ms (4.66 hours): a connect then
appears hours before the messages that follow it.

See [PD Analysis](features/pd_analysis.md) for full details.

### LogMetadata Catalog (48 bytes per entry)

On firmware 2.0.0 and later bytes 0x2C-0x2F hold a CRC-32 of bytes
0x00-0x2B, and only entries whose CRC holds are listed.

Returned with attribute 0x0200. The payload is either empty (no stored logs) or
an array of 48-byte entries. A live device with three recordings returned a
144-byte payload.

The recorder (V1.9.9) clears the entry at start (`0x000481b6`), writes the
interval and the sample limit, and rewrites the entry every 16 samples
(`0x000415aa`), so an active recording shows a count that lags by up to 15.
At stop it writes the completion marker (`0x00048192`). Boot recovery
(`0x00041118`) rescans flash for entries without the marker. Entries live in
`record/data.r` on LittleFS. A device from which all recordings had been deleted returned the empty
logical payload form.

| Offset | Size | Type | Field | Description |
|--------|------|------|-------|-------------|
| 0x00 | 16 | char[] | filename | e.g., "A01.d" |
| 0x10 | 1 | u8 | completion_marker | `0x45` once the recording stopped; 0 while active |
| 0x11 | 1 | u8 | interval_s | Sample interval in seconds (timer = value × 1000 ms) |
| 0x12 | 2 | u16 | sample_count | Number of samples |
| 0x14 | 2 | u16 | max_samples | Sample limit copied from settings-A `0x08` |
| 0x16 | 2 | u16 | unused | Never written; 0 |
| 0x18 | 4 | u32 | duration_seconds | count × interval when last updated |
| 0x1C | 4 | i32 | final_charge_uah | Matches the final sample accumulator |
| 0x20 | 4 | i32 | final_energy_uwh | Matches the final sample accumulator |
| 0x24 | 4 | u32 | data_offset | Offset from `0x98100000`: previous offset + count × 16 + 0x100, rounded up to 0x100 (`0x00040fbc`) |
| 0x28 | 8 | bytes | unused | Never written; zero from the memset at start |

The entry `… 45 0a 0902 1027 0000 50140000 …` (`reading_logs0.11`) reads:
finished, 10 s, 521 samples, limit 10000, 5200 s. Older readings of
`0x0A45` as one word and of `0x2710` as a 10 000 ms interval matched only
because the interval was 10 s and the limit 10000.

See [Offline Logs](features/offline_logs.md) for download protocol.

---

## Cryptography

### AES Keys (Single Source of Truth)

All encryption uses **AES-128 ECB** mode.

| Index | Key | Usage | Notes |
|-------|-----|-------|-------|
| 0 | `Lh2yfB7n6X7d9a5Z` | Memory read (0x44), firmware, offline logs | Primary key |
| 1 | `sdkW78R3k5dj0fHv` | Unknown | Unused in analyzed code |
| 2 | `Uy34VW13jHj3598e` | Unknown | Unused in analyzed code |
| 3 | `Fa0b4tA25f4R038a` | Streaming auth (0x4C) encrypt | Encryption key |
| 3' | `FX0b4tA25f4R038a` | Streaming auth (0x4C) decrypt | byte[1] = 'X' |

The bundled firmware decrypts correctly with `Lh2yfB7n6X7d9a5Z`. The similar
`...a4Z` string found during analysis does not decrypt that image and is not a
supported key variant.

**Key extraction from Mtools.exe:**

```text
Address 0x140184ac8: "NmR0R.uz3KgNOu4xufpWLh2yfB7n6X7d9a5ZBwLe..."
                                        ^^^^^^^^^^^^^^^^
                                        offset 0x14, length 0x10 = Key 0
```

See [Mtools Analysis](firmware/mtools_analysis.md) for key locations.

### MemoryRead (0x44) Encryption

**Request payload (32 bytes plaintext):**

```text
[0:3]   Address (u32 LE)
[4:7]   Size (u32 LE)
[8:11]  0xFFFFFFFF (magic)
[12:15] CRC32 of bytes 0-11
[16:31] 0xFF padding
```

Encrypted with Key 0 before sending.

**CRC32 calculation:**

```python
import binascii, struct
crc = binascii.crc32(struct.pack('<III', address, size, 0xFFFFFFFF)) & 0xFFFFFFFF
```

### StreamingAuth (0x4C) Encryption

Device encrypts challenge and session key with Key 3, returns encrypted result.

**Observed:** The device verifies bytes 8-19 against its 12-byte HardwareID.
An incorrect value produces response `0x0201` and empty AdcQueue responses;
the matching HardwareID produces `0x0203` and enables streaming.

---

## Communication Patterns

### Basic ADC Polling

```text
1. Connect (0x02)      → Accept (0x05)
2. GetData (0x0C)      → PutData (0x41) with ADC
   attr=0x0001
   [repeat every ~200ms]
3. Disconnect (0x03)   → Accept (0x05)
```

### AdcQueue Streaming

```text
1. Connect (0x02)      → Accept (0x05)
2. StreamingAuth       → 0x4C response (attr=0x0203)  [REQUIRED]
   (0x4C, encrypted payload with HardwareID)
3. StartGraph (0x0E)   → Accept (0x05)
   rate=0-3
4. GetData (0x0C)      → PutData (0x41) with AdcQueue samples
   attr=0x0002
   [repeat every 20-200ms]
5. StopGraph (0x0F)    → Accept (0x05)
6. Disconnect (0x03)   → Accept (0x05)
```

### PD Capture

```text
1. Connect (0x02)      → Accept (0x05)
2. GetData (0x0C)      → PutData with PdPacket
   attr=0x0010
   [repeat every ~40ms]
3. Disconnect (0x03)   → Accept (0x05)
```

**Note:** EnablePdMonitor (0x10) and DisablePdMonitor (0x11) are optional. The device buffers PD events by default and returns them via GetData polling. The purpose of these commands is unclear and needs further investigation.

### Memory Read

```text
1. Connect (0x02)      → Accept (0x05)
2. MemoryRead (0x44)   → Confirm (0xC4) + raw encrypted bytes
   [encrypted request]
   [repeat for each address]
3. Disconnect (0x03)   → Accept (0x05)
```

---

## Response Types

### Standard Responses

| Hex | Name | Size | Meaning |
|-----|------|------|---------|
| 0x05 | Accept | 4 bytes | Command succeeded |
| 0x06 | Reject | 4 bytes | Command failed |
| 0x27 | NotReadable | 4 bytes | Memory address not accessible |
| 0x41 | PutData | Variable | Data response |

### MemoryRead Data Blocks

**Important:** MemoryRead data responses are AES-128-ECB encrypted using `MEMORY_READ_KEY`
(`Lh2yfB7n6X7d9a5Z`). The entire response block must be decrypted before parsing.
These transfers have no protocol header or packet type. Collect exactly
`ceil(requested_size / 16) * 16` bytes, then decrypt the complete buffer.

| Address | Requested Size | Decrypted Content |
|---------|----------------|-------------------|
| 0x00000420 | 64 bytes | Model, hardware version, manufacturing date |
| 0x00004420 | 64 bytes | Firmware version and build information |
| 0x03000C00 | 64 bytes | Serial, UUID, timestamp |
| 0x40010450 | 12 bytes | HardwareID authentication blob |
| `0x98100000 + data_offset` | `sample_count * 16` | Offline log samples for one catalog entry |

## Empirical Findings (Captured Traffic)

- **Transaction coverage:** 4,789 GetData/PutData pairs from 13 source captures within a 20,862-row, 14-source dataset snapshot.
- **Common PutData sizes:** 52B (ADC only), 68B (ADC+PD status), 52–900B (AdcQueue), variable PD-only (≥18B preamble+events).
- **obj_count_words observation:** `(total_bytes / 4) - 3` for captured non-empty PutData packets, including chained responses.
- **Latency (median):** ADC 164 µs, PD 123 µs, ADC+PD 171 µs, AdcQueue 510 µs.
- **Empty responses:** A PutData with `obj_count_words=0` is valid when AdcQueue has no buffered samples.

## References

- [USB Transport](usb_transport.md) - USB layer details
- [Authentication](features/authentication.md) - 0x4C and 0x44 deep dive
- [AdcQueue](features/adcqueue.md) - Streaming implementation
- [Firmware Handlers](firmware/handlers.md) - Device firmware analysis
- [Mtools Analysis](firmware/mtools_analysis.md) - Windows app reverse engineering

### Community Implementations

- [chaseleif/km003c](https://github.com/chaseleif/km003c) - Python implementation
- [LongDirtyAnimAlf/km003c](https://github.com/LongDirtyAnimAlf/km003c) - Pascal datalogger implementation
- [fqueze/usb-power-profiling](https://github.com/fqueze/usb-power-profiling) - JavaScript WebUSB implementation
