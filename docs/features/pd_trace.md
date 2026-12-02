# USB PD State Trace

Attribute `0x0020` exposes two internal USB PD trace queues. The layout and
producers described here were reverse engineered from KM003C firmware V1.9.9
and verified against framed responses from a device running that version. They
must not be assumed to apply unchanged to other firmware versions.

## Payload Layout

The logical-packet extended header reports a size of zero. A parser must derive
the actual payload size from the two queue prefixes, including when another
logical packet follows in the same `PutData` response.

```text
[state_bytes: u8]
[state_code: u8][uptime_seconds: u32 LE]...
[protocol_bytes: u8]
[protocol_code: u8][uptime_seconds: u32 LE]...
```

Both byte counts must be multiples of five. Each firmware ring holds 40 records,
so each queue contains at most 200 record bytes. Reading the attribute drains
the returned records.

The timestamp is `get_uptime_ms() / 1000`, so its unit and resolution are whole
seconds even though the underlying device uptime has millisecond resolution.

## Type-C State Queue

**Firmware-derived (V1.9.9), observed.** `0x0000abb8` stores the new state
at `pd+0x23` and queues it with the uptime in seconds. The display code
(`0x00047f72`) converts it to a name through `0x0001ce8c`, which indexes a
table of 38 string pointers at image offset `0x00069d10` (runtime
`0x0006dd10`). The table order, not the order of the strings in the blob at
`0x0006a6a2`, gives the codes:

| Code | Firmware name | Code | Firmware name |
|------|---------------|------|---------------|
| `0x00` | Disabled | `0x13` | TrySink |
| `0x01` | ErrorRecovery | `0x14` | TryWaitSource |
| `0x02` | Unattached | `0x15` | AudioAccessory |
| `0x03` | AttachWaitSink | `0x16` | DebugAccessorySource |
| `0x04` | AttachedSink | `0x17` | AttachWaitAccessory |
| `0x05` | AttachWaitMonitor | `0x18` | PoweredAccessory |
| `0x06` | AttachWaitMonitorDefective | `0x19` | UnsupportedAccessory |
| `0x07` | AttachedMonitor | `0x1A` | DelayUnattached |
| `0x08` | AttachWaitCable | `0x1B` | UnattachedSource |
| `0x09` | AttachedCable | `0x1C` | DebugAccessorySink |
| `0x0A` | AttachWaitLightningPlug | `0x1D` | AttachWaitDebSink |
| `0x0B` | AttachedLightningPlug | `0x1E` | AttachedDebSink |
| `0x0C` | TryResistance | `0x1F` | AttachWaitDebSource |
| `0x0D` | AttachedResistance | `0x20` | AttachedDebSource |
| `0x0E` | CablePlugShortCircuit | `0x21` | TryDebSource |
| `0x0F` | AttachWaitSource | `0x22` | TryWaitDebSink |
| `0x10` | AttachedSource | `0x23` | UnattachedDebSource |
| `0x11` | TrySource | `0x24` | IllegalCable |
| `0x12` | TryWaitSink | `0x25` | Cable Cross |

This is ON Semiconductor's FUSB30x `ConnectionState` with monitor, cable,
Lightning and resistance states added; `0x00`-`0x04` match the reference
header exactly. `0x0001ce8c` bounds the index at `0x98` although the table
has 38 entries. The `Deb` spelling and "Cable Cross" are kept as the firmware
spells them.

Recorded traces agree: a phone disconnect gives `0x02` Unattached, and a
connect gives `0x12, 0x05, 0x07` (TryWaitSink, AttachWaitMonitor,
AttachedMonitor). Producers in V1.9.9 emit 1, 2, 3, 4, 5, 7, 8, 9, `0x0A`,
`0x0B`, `0x12` and `0x25`.

An earlier revision of this page listed the names in blob order, which put
AttachedResistance at `0x02` and left `0x25` unnamed. km003c-rs used that
order until its PR #71.

## Protocol Event Queue

The second queue mixes internal protocol-engine state transitions with two
direct receive-path markers. The state transition helper stores its argument as
the current protocol-engine state and appends that same byte to the queue. It is
called from more than 100 sites, and no corresponding state-name table has been
found.

One state and two direct markers are independently identified:

| Code | Meaning | Evidence |
|------|---------|----------|
| `0x00` | Disabled | Set by the protocol reset path called as the Type-C state detaches; also present in the hardware disconnect trace |
| `0x82` | ReceivedMessage | Appended at the common completion path after processing a received PD message or extended-message chunk |
| `0x83` | ExtendedChunkRequest | Appended after constructing an extended header with the Chunked and Request Chunk bits and signalling the request to the protocol task |

`0x82` is also present throughout the V1.9.9 Pixel 8 Pro hardware capture. The
`0x83` meaning is firmware-confirmed but has not yet been observed in a trace
response. Other values, including observed states `0x52` and `0x76..0x78`, must
remain lossless unknown values until their complete state semantics can be
established rather than guessed from isolated transitions.

**Likely names (V1.9.9 dispatcher compared with ON Semi's PD3 headers).**
The dispatcher at `0x0000ced4` (a `tbh` over 1-`0x3C`, then a second table
over `0x76`-`0x8A`) behaves like FUSB30x `PolicyState_t` for `0x00`-`0x3A`:

- `0x01` runs ErrorRecovery.
- `0x02`-`0x18` (source states) and `0x19` (SinkHardReset) fall to the
  default handler `0x00006f28`, which moves to state 3, as the reference
  does for an invalid state.
- `0x00007138` picks `0x0F` (SourceReady) or `0x24` (SinkReady) by power
  role. The UI's "Ready" check uses `0x24`.
- `0x25` sends Sink_Capabilities (SinkGiveSinkCap).
- `0x28` (SinkGiveSourceCap) goes straight to `0x36` (NotSupported).
- `0x3A` sends a 24-byte Vendor_Defined message (GiveVdm).

`0x3B` and `0x3C` have their own handlers and `0x3D`-`0x75` share the
generic VDM handler, so KM003C diverges from the reference from `0x3B` on.
`0x52` is a VDM-engine state. `0x76`-`0x7D` and `0x84`-`0x8A` are KM003C
additions. These names are not in the firmware and stay unconfirmed;
km003c-rs keeps the queue's values numeric.

## Firmware Locations

| Address | Name | Purpose |
|---------|------|---------|
| `0x0004286C` | `handle_get_data` | Serializes attribute `0x0020` |
| `0x00002C30` | `drain_5_byte_record_queue` | Drains a queue into the response |
| `0x00002C9E` | `queued_5_byte_record_bytes` | Returns `record_count * 5` |
| `0x0000DFDA` | `enqueue_pd_trace_event` | Appends one code/timestamp record |
| `0x0000ABB8` | `trace_pd_state_event` | Produces Type-C state transitions |
| `0x0000A81C` | `update_and_trace_pd_event` | Produces protocol events |
| `0x00008900` | `process_received_pd_message` | Emits receive markers `0x82` and `0x83` |
| `0x0000CDB2` | `reset_pd_protocol` | Selects protocol state `0x00` while detaching |
| `0x0000CED4` | `run_pd_protocol_state_machine` | Dispatches internal protocol-engine states |
| `0x0001CE8C` | Type-C state name lookup | Indexes the pointer table |
| `0x00069D10` | Type-C name pointer table | 38 pointers; the code order |
| `0x0006A6A2` | Type-C name strings | Blob of the names, not in code order |

## Hardware Validation

The request uses logical attribute `0x0020`, encoded as `40 00` in GetData
header bytes 2-3. Tests on V1.9.9 covered all of these cases:

- an empty trace (`00 00` payload);
- a single protocol event in a 15-byte response whose top-level object count
  decodes to zero;
- a full 40-record protocol queue while a Pixel 8 Pro connected;
- Type-C state events on phone connection and disconnection;
- an empty trace followed by attribute `0x0080` in the same response.

The chained capture confirms that the trace's zero size is not a terminator:
both queue prefixes must be consumed before parsing the next extended header.

## Remaining Validation

- Recover names for the remaining protocol-engine states without guessing from
  isolated transitions.
- Capture an extended-message exchange that produces marker `0x83`.
- Check whether other firmware versions use the same state codes and framing.
