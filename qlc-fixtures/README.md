# NocturNation QLC+ fixtures

QLC+ fixture definitions (`.qxf` files) for the NocturNation Lume
fleet. Drop these into QLC+'s user-fixtures directory, restart QLC+,
and they appear under the **NocturNation** manufacturer in the
fixture browser.

## Files

| File | Use when |
|---|---|
| `nocturnation-lume-group-v3-gain.qxf` | **Current.** 45 channels per group. Per-LED RGB baseline + group master gain + pattern overlay. Pairs with the global fixture below. |
| `nocturnation-global-grand-master.qxf` | **Current.** 2 channels at the top of the universe (grand master + blackout). Scales / cuts every group at once. |
| `nocturnation-lume-group-v2.qxf` | Retired. 40-channel pulse-and-wash block used through 2026. Kept for older saved workspaces; new work should use v3. |
| `nocturnation-lume-group.qxf` | Retired. 12-channel Epic-4 fixture. |

## The gain-universe layout

The DMX bridge expects **8 group blocks of 45 channels at the bottom of
the universe + a 2-channel global block near the top**:

| Address range | Patches as | Target |
|---|---|---|
| 1-45 | `Lume Group v3 Gain` | Group 1 |
| 46-90 | same | Group 2 |
| 91-135 | same | Group 3 |
| 136-180 | same | Group 4 |
| 181-225 | same | Group 5 |
| 226-270 | same | Group 6 |
| 271-315 | same | Group 7 |
| 316-360 | same | Group 8 |
| 361-508 | — | Reserved for future FX fixtures |
| 509-510 | `Global Grand Master` | Fleet-wide |

**Why 8 groups?** 8 × 45 = 360 channels, leaving ~150 channels of
universe headroom for future FX fixtures without needing a second
universe. The fleet is already partitioned into a small number of
addressable zones by [the random first-install group pick](#lume-groups-and-audience-distribution);
8 is comfortably more than the 3 zones punter badges land in and
enough for operator-assigned groups too.

**Why the global block?** The grand master lets an LD scale every
group's gain with one fader (classic DMX desk workflow). The blackout
flag gives a one-move panic cut that dominates per-group state.
Blackout is the only way to force every Lume dark without rewriting
every group's gain.

## Per-group channels (45 total)

Split into three sections: **scene-set** (slow, infrequent),
**live performance** (fast, LD-driven) and **overlay** (triggered).

### 1-36: Per-LED RGB baseline (scene-set)

Twelve LEDs × R/G/B. One channel per colour per LED, in LED order.
The LD sets a "scene" by programming each LED's colour here — these
move infrequently (per song, or when a new look is called up). On
the wire, each LED's colour emits as a mode-1 `LIGHT_WASH` frame
addressed to this group, so the Lume paints each pixel individually.

| Channel | Name |
|---|---|
| 1-3 | LED 1 R / G / B |
| 4-6 | LED 2 R / G / B |
| 7-9 | LED 3 R / G / B |
| ... | ... |
| 34-36 | LED 12 R / G / B |

### 37-40: Group master (live performance)

The LD's performance surface for this group.

| Channel | Name | What it does |
|---|---|---|
| 37 | Master R | Flat-colour override for the whole group. When any of 37/38/39 is non-zero, the Lume paints every LED this colour and ignores the per-LED baseline. Setting all three back to zero returns control to the per-LED scene. |
| 38 | Master G | |
| 39 | Master B | |
| **40** | **Master Gain** | **The live fader.** 128 = render the authored baseline exactly. 0 = group dark. 129-255 = overdrive — the Lume boosts each channel above the baseline. Honoured verbatim on USB-powered Lumes; clamped at unity on battery Lumes. |

The Master Gain channel is the one the LD rides during a song. All the
other channels in the block are scene-setting; Master Gain is the one
that moves at 20 Hz.

### 41-45: Pattern overlay (triggered)

| Channel | Name |
|---|---|
| 41 | Pattern Mask Lo (bits 0-7 of 12-bit tile mask) |
| 42 | Pattern Mask Hi (bits 8-11 in low nibble; upper 4 bits ignored) |
| 43 | Pattern R |
| 44 | Pattern G |
| 45 | Pattern B |

Setting the mask to a non-zero value with a pattern colour emits a
mode-2 `LIGHT_WASH` that lights the masked LEDs in the pattern
colour. Mask zero = no pattern. The 12-bit tile matches the Tildagon
perimeter ring exactly: one tile = one badge.

**Example masks:**

| Bits | Mask | Effect |
|---|---|---|
| `0b000000000001` | lo=1, hi=0 | LED 1 only |
| `0b000000111111` | lo=63, hi=0 | LEDs 1-6 |
| `0b000001000001` | lo=65, hi=0 | LEDs 1, 7 (alternating 6-apart) |
| `0b101010101010` | lo=170, hi=10 | Every second LED (walking pattern base) |
| `0b111111111111` | lo=255, hi=15 | All 12 LEDs (same as master override) |

## Global block channels (509-510)

| Channel | Name | What it does |
|---|---|---|
| **509** | **Grand Master** | Fleet-wide gain. Broadcast to all Lumes regardless of group. 128 = per-group gains honoured as-is; 0 = fleet dark; > 128 = fleet overdrive. |
| **510** | **Blackout** | ≥ 128 = every Lume forced dark; < 128 = per-group state honoured. The panic cut. |

Blackout dominates Grand Master: if Blackout is on, the fleet is dark
regardless of what Grand Master says.

## Lume groups and audience distribution

NocturNation is **audience-owned merch** — punters buy or are given
a NocturNation-flashed badge and bring it to the show. The LD has no
opportunity to pre-configure each device by hand. For independent
zone control to be possible, the badge fleet **self-distributes into
addressable groups** without any operator touch.

**How it works.** The first time the NocturNation app runs on a
device, it rolls a random group in **[1, 3]** and persists it. From
then on the value is sticky — the same badge always lands in the
same zone unless the owner explicitly changes it via the in-app
settings menu. Across a large audience this gives:

- **Group 1**: ~33 % of the fleet
- **Group 2**: ~33 % of the fleet
- **Group 3**: ~33 % of the fleet

Groups 4-8 reach nobody by default. They are available for
operator-assigned groups (e.g. a tech-crew sub-fleet manually set
to group 4) or future expansion.

**Group 0 broadcast is not part of this universe layout.** The old
v2 fixture had a broadcast block; the v3 gain fixture doesn't — grand
master + blackout at 509-510 cover the fleet-wide operations the old
broadcast block was mostly used for. If you need to push a per-LED
scene to every Lume at once, duplicate it across all three
audience-populated groups (1-3) in your show file.

## Per-Stick brightness setting (not a DMX channel)

Each Stick (Plus2 / S3 / Atom Lite) has a **per-device LED-strip
brightness** scaler that the LD does *not* control via DMX — it's
set on the device itself (Config menu on the Stick, or a short press
of the front button in Lume mode). Hardware-side safety cap to
prevent the strip from drawing more current than the device's power
supply can deliver.

**LD-facing implication.** When you push Master Gain to overdrive
(e.g. 200) and a Lume looks only marginally brighter than unity, the
per-device brightness cap is the limiter, not your DMX value. The
fix is to bump the device's brightness setting — not the DMX.

## Patching the fixture in QLC+

In QLC+'s **Fixtures** panel:

1. **Add fixture** → manufacturer **NocturNation** → model
   **Lume Group v3 Gain (DMX bridge)** → mode **Group (45ch)**.
2. Set the base address to 1 (group 1), 46 (group 2), ...,
   316 (group 8). Patch as many groups as your show needs.
3. **Add fixture** → **Global Grand Master** → mode **Global (2ch)**,
   base address 509. One instance, always.

Each per-group fixture exposes 14 RGB heads inside QLC+'s fixture
browser so you can use the colour-picker widgets on individual LEDs,
on the master-override RGB, and on the pattern colour.

## Versioning

| Version | Date | Change |
|---|---|---|
| **v3-gain** | **2026-12-22** | **New fixture. 45-ch block with per-LED RGB + group master + pattern overlay. Replaces v2's pulse-and-wash block. Pulse controls retired from the LD surface; they live at the show-cue layer now.** |
| v2 0.3.0 | 2026-06-23 | Added Raw R/G/B/Enable (channels 24-27) for direct stage-LD control. |
| v2 0.2.1 | (Epic 7) | 40-channel block; per-group instances; Pulse + Wash with extended params. |
| v1 0.1 | (Epic 4) | Original 12-channel fixture. |
