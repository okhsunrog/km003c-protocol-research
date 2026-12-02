# Firmware Versions

Behaviour that differs between KM003C firmware releases, the releases checked
on hardware, and the addresses of key functions in V1.9.9 and V2.0.7.

## Hardware matrix

Each release below was installed on one meter (HW 2.1) with full readback and
probed for the version-dependent behaviour: the ADC reply tail at 2 and
1000 SPS, the GetData mask served without StreamingAuth, the dangling `next`
bit, PdTrace stamps right after boot, and the LogMetadata CRC.

| Firmware (build date) | No-auth GetData mask | ADC bytes 38-43 | PdTrace stamps | LogMetadata 0x2C |
|---|---|---|---|---|
| 1.8.6 (2024.1.15) | `0x19` | CC2 avg + rate, D+ avg, D- avg | seconds | zero |
| 1.9.5 (2025.1.7) | `0x19` | same | seconds | zero |
| 1.9.9 (2025.9.22) | `0x19` | same | seconds | zero |
| 2.0.0 (2026.3.26) | `0x7f` | rate, I²C 0x19 value, capacity, `ff` | milliseconds | CRC-32 |
| 2.0.1 (2026.4.21) | `0x7f` | same | milliseconds | CRC-32 |
| 2.0.5 (2026.7.31) | `0x7f` | same | milliseconds | CRC-32 |
| 2.0.6 (2026.8.10) | `0x7f` | same | milliseconds | CRC-32 |
| 2.0.7 (2026.9.29) | `0x7f` | same | milliseconds | CRC-32 |

No public release lies between 1.9.9 and 2.0.0, so the change happened there.
gopower-z placed it at 2.0.1, but its 2.0.0 was the different 2025.2.20 build
bundled with Windows app 3.0.0; that build has not been checked here.

Observed on every 2.x release:

- AdcQueue, PdTrace and UFCS are served at auth level 0. With mask `0x0005`
  the ADC packet keeps `next = 1` (bit 0x4 survives the `0x7f` mask), while
  `0x0101` does not (bit 0x100 is stripped). After StreamingAuth `0x0101` also
  leaves `next = 1`. On 1.x neither mask dangles without auth, since `0x19`
  strips 0x4.
- The ADC reply reads `00 80 | 03 f0 00 00 ff 0c` at 1000 SPS: the constant at
  36, the rate index alone in byte 38, `0xf0` (or `0x00`) in byte 39, zero
  capacity, `0xff` in byte 42.
- PdTrace right after boot holds Unattached, TryWaitSink, AttachWaitMonitor,
  AttachedMonitor stamped 8, 20-21, 60-61 and 125-126 against an uptime of
  about 7.5 s, so the stamps are milliseconds. 1.x stamps the same four states
  0 (whole seconds). The protocol queue holds `0x00, 0x77, 0x79` on 2.x and
  `0x00, 0x74, 0x75` on 1.x.
- An idle session ends with an unsolicited `03 tid 00 00` Disconnect 10.0 s
  after the last command. The packet waits in the endpoint, so a new session
  can read it as the answer to its Connect.
- Settings-A offset 0x10 holds the clock base StreamingAuth sets: Unix seconds
  of the meter's power-on, from the host's timestamp.

## Code differences, V1.9.9 to V2.0.7

From the V2.0.7 disassembly (image offsets, same 0x4000 base). Items marked
*observed* were also seen on hardware.

| Area | V1.9.9 | V2.0.7 |
|---|---|---|
| No-auth GetData mask | `and 0x19` (`0x0004289c`) | `and 0x7f` (`0x00041194`) *observed* |
| GetData handler | `0x0004286c`, sends itself | `0x0004116c`, returns a length; sent at `0x0001bca0` |
| Dangling `next` | – | each branch clears its bit, `next` is set while bits remain; unserved bits are never cleared *observed* |
| Uptime tick | 64-bit at RAM `0x2001fd18` (`0x0004a00c`) | 32-bit at RAM `0x2001a5a4` (`0x00049244`); wire fields unchanged |
| PdTrace stamp | seconds (`0x0003f558`) | milliseconds (`0x0003ca6c`) *observed* |
| PdTrace receive markers | `0x82`, `0x83` | `0x86`, `0x87`; other protocol codes shifted (callers pass `0x88-0x8d` vs `0x84-0x89`) |
| Type-C name table | `0x00069d10` | `0x0006a3b4`; 0x0A/0x0B named AttachWaitTestPlug/AttachedTestPlug |
| ADC reply bytes 38-43 | CC2 average + rate, D+ avg, D- avg | rate; I²C device 0x19 value (likely accelerometer, updated only with settings-A bit 27); 1000 × present ÷ full capacity (likely a battery gauge, non-zero only in protocol state 0x79); `0xff` *observed* |
| PD event ring | 252 bytes | 320 bytes; PdPacket carries up to 0x140 event bytes |
| Software BMC receiver | rejects CRC mismatches | computes the CRC and returns success anyway (`0x0006f00e`); no preamble check; so 0x26 and 0x66 receive errors cannot occur. A frame with a bad CRC is logged as a normal record *observed* |
| Second decode | – | after the meter's own GoodCRC, the rest of the capture is decoded again and logged as a second message |
| SOP' records | as received | message types with bit 4 set or 0x0a/0x0b rewritten to VDM, Extended cleared; purpose unknown |
| Status records | always written | not written while `pd+0` is 5 (meaning unknown) |
| StreamingAuth | timestamp ignored | stores (host time − uptime) ÷ 1000 at settings-A 0x10 *observed* |
| Idle Disconnect | 5 s after the first Connect, 120 s after a repeated one | ~10 s without commands *observed* |
| LogMetadata | `record/data.r` catalog, bytes 0x28-0x2F unused | directory block stored twice; CRC-32 of bytes 0-0x2B at 0x2C *observed*; names always `A%02d.d`; at most 32 logs |
| CDC (EP2) | – | commands 0x01-0x16 and 0x63-0x7A; a push mode streams AdcQueue, PdTrace, PdPacket and UFCS every 10 ms, cleared an hour after the last CDC command |

V2.0.7 addresses of the main functions: USB task loop `0x0001b894` (dispatcher
inlined, switches at `0x0001b928`/`0x0001bd56`), pre-Connect gate
`0x0001b90c`, AdcQueue producer `0x00013c46`, StartGraph `0x0001c48a`, rate
setter `0x00013e34`, PD record writers `0x0000acfc`/`0x0000aef0`, PD transmit
`0x00005430`, PHY task `0x0001ad58`, BMC receiver `0x0006ecea` (RAM
`0x1fff8273`), policy dispatcher `0x0000c888`, EnablePdMonitor `0x0001c42e`,
MemoryRead `0x000415bc`, StreamingAuth `0x0001c502`, LogMetadata reader
`0x0003f588`.

## PD event records in both versions

Only two functions write the PD event ring in V1.9.9 (message writer
`0x0000b418`, status writer `0x0000b548`, both through the timestamp appender
`0x0000b39e`) and in V2.0.7 (`0x0000acfc`, `0x0000aef0`, appender
`0x0000ac7c`); nothing else advances the ring's write index. The message
writer's size byte is the flag plus 4 × NDO + 7, so it always fits six bits.
The status writer's call sites in V2.0.7 pass the same events as V1.9.9:
1 and 2 with the CC line, 4 and 5 sent (`local` 1) and received (`local` 0),
`0x96` and receive errors under event 6. The vendor PC app also decodes
"long" records (bit 7 clear, bit 5 set, with a u16 length) and status events
3, 7 and 8 (BadMessageId, MonitorType, BigMessage), as open-powerz reports;
the KM003C firmware writes neither, so they presumably belong to other meter
models the app supports.

## Releases

ChargerLAB's update server lists 31 builds from 1.5.1 alpha (2022-10-10) to
2.0.7 (2026-09-29); its catalog describes a 1.9.9 build (2025.9.22, 453828 B)
that the server no longer serves. The vendor's Google Drive holds 21 KM003C
packages from 1.7.9 on, identical to the km003c-resources mirror. Releases
known but not downloadable: 2.0.8 (WeChat, unconfirmed), 1.9.8, factory 1.9.1,
factory 1.9.5 (2025.1.6), and the Windows-app 2.0.0 (2025.2.20).
Same-numbered builds differ for 1.9.5, 1.9.9, 2.0.1, 2.0.5 and 2.0.6; the
file named `KM003C_V2.0.0.mencrypt` on the Drive contains 2.0.1 (2026.4.9).
