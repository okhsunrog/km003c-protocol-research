# AdcQueue Streaming

High-rate power measurement streaming via attribute 0x0002.

For packet headers and general protocol, see [Protocol Reference](../protocol_reference.md).

---

## Quick Start

```python
# 1. Connect
send([0x02, tid, 0x00, 0x00])

# 2. Auth (required for streaming) - must include HardwareID!
# See authentication.md for how to read HardwareID from device
hardware_id = bytes.fromhex('3037314b42500dff110affff')  # Example - device specific!
auth_payload = encrypt_auth(hardware_id)  # AES-128-ECB with Fa0b4tA25f4R038a
send([0x4C, tid, 0x00, 0x02] + auth_payload)

# 3. Start Graph at 50 SPS (rate_index=2)
send([0x0E, tid, 0x04, 0x00])

# 4. Wait ~1 second for samples to accumulate

# 5. Request AdcQueue data
send([0x0C, tid, 0x04, 0x00])  # GetData attr=0x0002
response = read()  # Extended-header chunk=N, followed by N × 20-byte samples

# 6. Stop when done
send([0x0F, tid, 0x00, 0x00])
```

**Key insight:** Authentication (0x4C) is required for AdcQueue - without it, StartGraph succeeds but returns 0 samples. The payload must contain the device's 12-byte HardwareID (from address 0x40010450). See [Authentication](authentication.md) for details.

---

## Sample Structure (20 bytes)

| Offset | Size | Type | Field | Units |
|--------|------|------|-------|-------|
| 0 | 2 | u16 | Sequence | Device time, bits 0-15 (ms) |
| 2 | 2 | u16 | Marker | Device time, bits 16-31 (historical name) |
| 4 | 4 | i32 | VBUS | µV (microvolts) |
| 8 | 4 | i32 | IBUS | µA (microamperes, signed) |
| 12 | 2 | u16 | CC1 | 0.1 mV/count at 2 SPS; 1 mV/count otherwise |
| 14 | 2 | u16 | CC2 | Rate-dependent, as above |
| 16 | 2 | u16 | D+ | Rate-dependent, as above |
| 18 | 2 | u16 | D- | Rate-dependent, as above |

`(marker << 16) | sequence` is the sample's device time in milliseconds, on
the same clock as the PD timestamps; see
[Device Timebase](../protocol_reference.md#device-timebase). The `marker` values
once recorded as opaque (`0x03`, `0x04`, `0x08`, `0x09`, `0x3B`, `0x3C`) are
simply the upper time bits.

**Not included:** Temperature, min/max/avg statistics, VDD

**To get temperature:** Request ADC (attr 0x0001) periodically and merge.

---

## Sampling Rates

### StartGraph Command (0x0E)

```text
Format: [0x0E, TID, rate_index << 1, 0x00]

Logical index → wire byte 2 → sample rate:
  0x00 → 0x00 → 2 SPS (effective ~1.8 SPS observed)
  0x01 → 0x02 → 10 SPS
  0x02 → 0x04 → 50 SPS
  0x03 → 0x06 → 1000 SPS
```

The logical rate index occupies the control header's `attribute` bitfield, which
starts at bit 17. Raw packets therefore contain the index shifted left by one in
byte 2. The Rust `GraphSampleRate` enum and Python `RATE_*` constants use logical
indices; `km003c.create_packet()` encodes the bitfield automatically.

### StopGraph Command (0x0F)

```text
Format: [0x0F, TID, 0x00, 0x00]
Response: 0x05 (Accept)
```

---

## Packet Structure

### Response Format

```text
[0:4]   Main header (4 bytes)
        - Type: 0x41 (PutData)
        - TID
        - obj_count_words

[4:8]   Extended header (4 bytes)
        - Attribute: 0x0002
        - Next: 0
        - Chunk: number of samples in this response
        - Size: 20 (bytes per sample, not total payload size)

[8:N]   Payload: N × 20-byte samples
```

**Number of samples:** extended-header `chunk`; verify that the remaining
payload contains exactly `chunk × 20` bytes.

Typical packet contains 5-50 samples (100-1000 bytes total).

---

## ADC vs AdcQueue

| Feature | ADC (0x0001) | AdcQueue (0x0002) |
|---------|--------------|-------------------|
| Purpose | Detailed snapshot | High-rate logging |
| Size | 44 bytes (1 sample) | 20 bytes × N samples |
| Samples/packet | 1 | 5-50 |
| Temperature | Yes | No |
| Statistics | Yes (min/max/avg) | No |
| D+/D- | Yes | Yes (modern firmware) |
| Sequence number | No | Yes |
| Typical rate | ~5 Hz | Up to 1000 SPS |

**Recommendation:** Use AdcQueue for graphing, ADC for status displays.

---

## Implementation Notes

### Initialization Sequence

1. **USB reset** - Clean device state
2. **Wait 1.5 seconds** - Device needs initialization time
3. **Auth (0x4C)** - Payload must contain HardwareID (see [Authentication](authentication.md))
4. **StartGraph (0x0E)** - With rate index
5. **Poll AdcQueue** - Request attribute 0x0002 every 100-200ms
6. **StopGraph (0x0F)** - When done

### Monitoring Dropped Samples

Check the sample times for gaps. Joining `marker` and `sequence` gives a 32-bit
millisecond time, so gaps of any length up to the 49.7-day wrap are
unambiguous:

```python
sequence_steps = {0: 500, 1: 100, 2: 20, 3: 1}
step = sequence_steps[rate_index]
time_ms = (sample.marker << 16) | sample.sequence
elapsed = (time_ms - last_time_ms) & 0xFFFFFFFF
if elapsed == 0 or elapsed > 0x7FFFFFFF:
    continue  # a repeat of a sample already delivered: drop it
if elapsed != step:
    missing = max(elapsed // step - 1, 0)
    print(f"Dropped {missing} samples")
last_time_ms = time_ms
```

The time is a 1 kHz timebase, not a sample ordinal. Its expected steps are
500, 100, 20, and 1 ms at 2, 10, 50, and 1000 SPS respectively.

The device can send samples again. When a poll drains the 64-slot ring in the
same millisecond a sample is written, the next poll returns 63 samples from the
oldest slot, and the ones already delivered come back byte for byte. A
ten-minute 1000 SPS capture had one such race: 46 repeats, seen as a 45 ms step
backwards among 600 039 samples. Drop every sample at or before the last
accepted time, as above; a step back of more than 63 sample periods means the
meter restarted.

### Buffer Behavior

- Device buffers samples in circular buffer
- First request after StartGraph returns accumulated samples (~1 second worth)
- Subsequent requests return samples since last poll
- More samples = longer time between requests

### Attribute 0x0004 (ATT_ADC_QUEUE_10K)

Named by the vendor app but **not implemented** by the firmware. Requested
alone it gets a PutData header with no logical packets; combined with other
bits it is left out, and the last packet that is sent keeps `next = 1` (firmware
2.0.7). All captures, including 1000 SPS, use attribute 0x0002.

---

## Python Example

```python
import usb.core
import struct
import time

def parse_adcqueue_sample(data, offset, rate_index):
    seq, marker, vbus_uv, ibus_ua, cc1, cc2, dp, dm = struct.unpack_from(
        '<HHiiHHHH', data, offset
    )
    aux_lsb_v = 0.0001 if rate_index == 0 else 0.001
    return {
        'sequence': seq,
        'vbus_v': vbus_uv / 1_000_000,
        'ibus_a': ibus_ua / 1_000_000,
        'cc1_v': cc1 * aux_lsb_v,
        'cc2_v': cc2 * aux_lsb_v,
        'dp_v': dp * aux_lsb_v,
        'dm_v': dm * aux_lsb_v,
    }

def parse_adcqueue_response(data, rate_index):
    ext_word = int.from_bytes(data[6:8], 'little')
    sample_count = data[6] & 0x3F
    sample_size = ext_word >> 6
    if sample_size != 20 or len(data) != 8 + sample_count * sample_size:
        raise ValueError("Malformed AdcQueue response")
    payload = data[8:]
    return [
        parse_adcqueue_sample(payload, i * sample_size, rate_index)
        for i in range(sample_count)
    ]

# Example: 50 SPS streaming
# NOTE: You need the device's HardwareID for auth - see authentication.md
from Crypto.Cipher import AES
import struct, time, os

hardware_id = bytes.fromhex('3037314b42500dff110affff')  # YOUR device's serial!
plaintext = struct.pack('<Q', int(time.time()*1000)) + hardware_id + os.urandom(12)
auth_payload = AES.new(b'Fa0b4tA25f4R038a', AES.MODE_ECB).encrypt(plaintext)

device.write(0x01, bytes([0x02, 0x01, 0x00, 0x00]))  # Connect
device.read(0x81, 64)

device.write(0x01, bytes([0x4C, 0x02, 0x00, 0x02]) + auth_payload)  # Auth
device.read(0x81, 64)

device.write(0x01, bytes([0x0E, 0x03, 0x04, 0x00]))  # StartGraph 50 SPS (rate_index=2)
device.read(0x81, 64)

time.sleep(1.0)

device.write(0x01, bytes([0x0C, 0x04, 0x04, 0x00]))  # GetData AdcQueue
response = device.read(0x81, 1024)
samples = parse_adcqueue_response(bytes(response), rate_index=2)

for s in samples:
    print(f"#{s['sequence']:4d}: {s['vbus_v']:.3f}V {s['ibus_a']*1000:.1f}mA")

device.write(0x01, bytes([0x0F, 0x05, 0x00, 0x00]))  # StopGraph
device.read(0x81, 64)
```

---

## Performance Data

From capture analysis:

| Mode | Effective Rate | Samples/Packet | Request Interval |
|------|----------------|----------------|------------------|
| 1000 SPS | ~956 SPS | 38-40 | 42 ms |
| 50 SPS | ~47 SPS | 5-10 | 100-200 ms |
| 10 SPS | ~9.6 SPS | 2-5 | Variable |
| 2 SPS | ~1.8 SPS | 1-2 | 1 second |

Maximum sustained throughput: ~1000 samples/second at 1000 SPS mode.

## Dataset Snapshot (usb_master_dataset.parquet)

- Total packets: ADC 1,877 vs AdcQueue 290
- AdcQueue size: 100–960 bytes (5–48 samples per response)
- Example captures:
  - `orig_adc_1000hz.6`: 220 AdcQueue responses, 8,798 samples, ~956 SPS
  - `orig_adc_50hz.6`: 60 responses, 320 samples, ~47 SPS
  - `pd_adcqueue_new.11`: mixed rates (2/10/50/1000 SPS) in one session

## Notes & Edge Cases

- Attribute 0x0004 (ATT_ADC_QUEUE_10K) is defined in docs but never observed in 20k+ packets, including 1000 SPS runs. Use attribute 0x0002 for all streaming.
- Extended header `size=20` is the per-sample size; compute samples as `(payload_len - 8) / 20`.
- Empty PutData (obj_count_words=0) is valid when the device buffer is empty—retry later.
- Tested on real hardware (2025-10-05): minimal sequence works, 50 SPS shows graph icon, first poll returns ~50 accumulated samples. Reproduction script: `scripts/run_adcqueue_single.py`; hardware tests: `tests/integration/test_integration_device.py`.
