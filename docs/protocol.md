# LUX/Euromate IR Protocol — Wire Specification

The protocol is a device-specific variant of **TCL112AC** as implemented in
[IRremoteESP8266](https://github.com/crankyoldgit/IRremoteESP8266)
(`src/ir_Tcl.h`). That library sends LSB-first and this repo reads MSB-first,
so every wire byte here is `bit_reverse(logical TCL byte)`. This does not
prove that TCL built the unit. Known differences: TURBO is wire bit `0x02`
(TCL: `0x04`), and byte 6 bit `0x01` plus byte 11 carry I-FEEL.

## Overview

Every button press transmits **two frames**:
- **Frame A** — 14-byte special frame. The component sends it as a constant.
- **Frame B** — 14-byte command frame carrying mode/temp/fan/aux state.

Gap between A and B: ~200 ms (150–400 ms observed).

Carrier: 38 kHz, duty 50 %.

Bit encoding (µs):
- Header: 3145 mark, 1560 space
- Bit mark (constant): 550 (remote measured at 520–580; the old value 243
  was the zero space copied by mistake, and the AC ignored many such frames)
- Bit space 0: 243
- Bit space 1: 1063
- Trailing mark after last bit: one bit mark

Bytes are transmitted MSB-first over the wire, but the AC internally
interprets each byte as LSB-first. This matters for the checksum (see
below).

## Frame A (special frame)

```
Sent:      c4 d3 64 40 00 02 00 00 01 00 00 00 00 a7
Seen once: c4 d3 64 40 00 06 00 00 01 00 00 00 00 a0
```

Byte 3 = 0x40 identifies it. The component always sends the first frame
(`FRAME_A` in `protocol.cpp`). Byte 8 = `0x01` is undefined in TCL.

The checksum adds an offset of `0x0f` to the logical sum:

```python
def frame_a_checksum(payload_13_bytes: bytes) -> int:
    total = sum(bit_reverse(b) for b in payload_13_bytes) + 0x0f
    return bit_reverse(total & 0xff)
```

All 72 clean Frame A captures match this formula.

**Byte 5 bit `0x04` has an unknown effect.** TCL calls it "Quiet". It is set
in one capture (`capture2.log`, 20:45:47), possibly a MUTE press. In a live
test the AC accepted it: toggling only this bit made the AC beep, so it
changes AC state. It does **not** silence the beep. The intended effect is
still unknown, so the component does not send it. See `docs/verification.md`.

## Frame B (command)

```
byte:  0  1  2  3  4  5  6  7  8  9 10 11 12 13
       c4 d3 64 80 XX YY ZZ TT AA 00 00 II CC KK
                     |  |  |  |  |        |  |  └─ checksum (see below)
                     |  |  |  |  |        |  └──── mode base + swing_h flag
                     |  |  |  |  |        └─────── I-FEEL room temp (LSB-first) or 0
                     |  |  |  |  └──────────────── aux slot (fan/swing_v/sleep)
                     |  |  |  └─────────────────── temperature nibble
                     |  |  └────────────────────── mode + health/turbo/ifeel flags
                     |  └───────────────────────── power + ECO + beep bit
                     └──────────────────────────── timer flag (0x00 non-timer)
```

Byte 3 = 0x80 identifies a command frame (0x40 = preamble).

### Byte 4 — timer flag
- `0x00`: not a timer frame.
- `0x10`: timer active. **Not implemented in this component.**

### Byte 5 — power + ECO + beep
| Bit | Meaning |
|---|---|
| 0x20 | Power ON (0 = OFF) |
| 0x10 | Off-timer enabled. **Not implemented in this component.** |
| 0x04 | Beep. Set = the AC beeps on receipt; cleared = it applies the command silently. Confirmed live 2026-11-24 |
| 0x02 | Unknown. Set in many remote frames; the component never sends it |
| 0x01 | ECO active |

Captured wire values: `0x24` (on), `0x26` (on, bit `0x02`), `0x27`
(on, bit `0x02`, ECO), `0x04` (off).

**Beep bit `0x04`.** The original remote always sets it. The component
clears it by default (`set_beep(false)`), so commands from ESPHome are
silent. The AC applies such frames: a live test confirmed it by sound and by
power draw. `decode()` rejects frames without the bit, which is harmless
because the remote never sends them. See `docs/verification.md`.

**Bit `0x02` is unknown.** TCL112AC uses it for the display light (set =
off). On this unit it toggles in captures and clears on a MODE press, but
no labeled capture or hardware test shows what it does. `decode()` ignores
it and `encode()` never sets it.

### Byte 6 — mode + feature flags
Upper 4 bits = mode:
| Mode | Value |
|---|---|
| COOL | 0xc0 |
| HEAT | 0x80 |
| DRY | 0x40 |
| FAN | 0xe0 |
| AUTO | 0x10 |

Lower 4 bits = flags:
| Bit | Meaning |
|---|---|
| 0x08 | HEALTH active |
| 0x02 | TURBO active (AC also forces byte 7 = 0xf0 and byte 8 = 0xa0) |
| 0x01 | I-FEEL active (byte 11 carries room temperature) |
| 0x04, 0x10, 0x20 | Reserved; never seen set |

### Byte 7 — temperature (upper nibble)
Temperature 16..31 °C maps to a 4-bit code stored in the upper nibble:

| °C | Nibble | °C | Nibble |
|---|---|---|---|
| 16 | f | 24 | e |
| 17 | 7 | 25 | 6 |
| 18 | b | 26 | a |
| 19 | 3 | 27 | 2 |
| 20 | d | 28 | c |
| 21 | 5 | 29 | 4 |
| 22 | 9 | 30 | 8 |
| 23 | 1 | 31 | 0 |

Equivalent formula: `nibble = bit_reverse_4(31 - temp)`. The lower nibble
is always 0.

### Byte 8 — fan + swing-V bit-field, sleep sentinel
Fan speed uses the top bits (mask `0xe0`), swing-V the bits `0x1c`. The two
combine by OR, e.g. `0x5c` = fan LOW + swing-V, `0xdc` = MED + swing-V,
`0xbc` = HIGH + swing-V (live capture 2026-12-07). Only sleep (`0x80`) is an
exclusive sentinel. Base values:

| Value | Meaning |
|---|---|
| 0x00 | fan AUTO, no swing-V, no sleep |
| 0x40 | fan LOW |
| 0xc0 | fan MED |
| 0xa0 | fan HIGH (also auto-set by AC when mode=FAN or TURBO) |
| 0x1c | swing-V active |
| 0x80 | sleep active |

Sleep cannot combine with fan or swing-V bits.

### Bytes 9, 10 — reserved
Always `0x00` in non-timer frames.

### Byte 11 — I-FEEL sensor value
- `0x00` when I-FEEL is off.
- Bit-reversed room-temperature integer (°C) when I-FEEL is on. Example: 27 °C → `bit_reverse(0x1b) = 0xd8`.

### Byte 12 — swing-H + mode base
Upper nibble bit `0x10` = swing-H active.
Lower nibble = mode-dependent constant: `0x01` for COOL/DRY/FAN, `0x00` for HEAT/AUTO.

### Byte 13 — checksum

```python
def bit_reverse(b: int) -> int:
    r = 0
    for i in range(8):
        if b & (1 << i):
            r |= 1 << (7 - i)
    return r

def checksum(payload_13_bytes: bytes) -> int:
    total = sum(bit_reverse(b) for b in payload_13_bytes) & 0xff
    return bit_reverse(total)
```

Verified against 33+ organic captures — 100 % match.

## References

- Raw capture logs: `tests/captures/capture{,2,3}.log`
- Fixtures: `tests/fixtures.json`
- Encoder/decoder: `components/lux_chigo_ir/protocol.{h,cpp}`
