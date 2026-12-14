# DIY-Video — Pixel counter and pixel data load timing review

*Status: findings for review only. No schematic or PCB file has been changed.*

## 1. Scope and method

- **Source.** The saved schematic files in the working tree on branch `ai` (uncommitted edits included), read through the Konnect MCP server v0.25.0 (`get_sheet_hierarchy`, `list_schematic_components`, `list_schematic_labels`, `get_component_nets`, `get_net_components`). Net connectivity comes from KiCad's own netlist export of the root `DIY-Video.kicad_sch`, so cross-sheet links through global labels, hierarchical pins and buses are already resolved.
- **Sheets traced:** BitmapPixelCounter, BitmapDataCounter, BitmaPixelData, AddressReguster (BitmapAddressRegister), bitmapMemory, viewport, FrameTiming and xycounter.
- **Part behaviour.** Standard TI 74LS datasheet behaviour is assumed. On the 74LS163, `~MR` (pin 1) is a **synchronous** clear and `~PE` (pin 9) is a **synchronous, active-low** parallel load that overrides counting. Load beats count, and clear beats load.
- **Clock.** `14M` is taken as 14.318 MHz, a period of about 69.8 ns. The delay figures below are approximate LS worst-case values, used for budgeting only.
- **PCB.** The PCB was ignored, as instructed.

## 2. Summary

| # | Fault | Where | Severity | Cause of the HDL deadlock? |
|---|-------|-------|----------|-------------------|
| F1 | `~PE` tied to GND, so the counters reload 0000 on every clock | U21, U23, U26, U28 (and U1–U6, U102) | Critical | Yes: no clock edges come out of either divider |
| F2 | Synchronous clear on a counter whose clock is gated off (tri-stated) while the clear is asserted | U23 (`PT0` from U22), U28 (`PT0` from U27) | Critical | **Yes, the most likely cause**: U23 and U28 never leave the X / undefined state |
| F3 | The bitmap address counter clock `~{HLoad}` has no driver | U78–U81 CP | Critical | Yes: the RAM address never advances or reloads |
| F4 | `~{BitmapRead}` has no driver, and `~{HFetchEnable}` is generated but used nowhere | U71 `~OE` (via U137), U74/U75 `OE`, U70 `CE` | Critical | Yes: the display never enables the RAM onto `BD` |
| F5 | Same synchronous-control-on-a-gated-clock pattern on the shift counter and the address counter | U31 `~PE`, U78–U81 `~PE` (Reload) and `~MR` (`~{RRMR}`, `~{VSync}`) | High | Contributes: the start-of-line and start-of-frame state is never set |
| F6 | `PixelClock` and `LoadPixelData` come from identical divider chains with identical selects, so they run at the same rate | U26–U29 vs U21–U24 | High | No. Wrong pixels once it runs |
| F7 | A transparent latch (74LS373) passes RAM data while it changes | U30 | High | No. Late or corrupt data |
| F8 | The fixed 2-clock lead of fetch over load over count is shorter than a byte period, so each byte is captured at the end of its own slot | viewport U18/U114 windows vs BitmapDataCounter | High | No. This is the "late loading" |
| F9 | The RAM round-trip exceeds the byte period in the fastest modes | U78 → U74/75 → U71 → U77 → U139 → U30 | Medium | No |
| F10 | Window enables come through asynchronous SR latches fed by partial-decode NAND gates: hazard glitches, and more than one clock of latency | viewport U12, U13, U20, U112, U113, U18, U114, U115 | Medium | No. Hardware-only jitter |
| F11 | The 74LS151 select S0 is driven by `PixelClock` itself | U33–U39 S0 | Medium | No. Pixel order and glitches |

**Note on the HDL result.** F1 also applies to the X/Y position counters (U1–U6, `~PE` = GND). On real 74LS163s the raster counters would never count either. If the HDL run showed X/Y counting normally, the HDL 74LS163 model treats `~PE` as active-high, or the simulated netlist is not this schematic. Please check this before trusting other simulation results. F2–F4 deadlock the data path whatever the `~PE` model does.

## 3. Signal chain as drawn

```
14M ─┬─ U1..U6 (X/Y, xycounter) ── X[0..11] ── viewport decodes (U12,U13,U20,U112,U113 74LS30/20)
     │                                              │ SR latches U18 / U114 (74LS00)
     │                                              ▼ OR with ~VCountEnable (U115 74LS32)
     │                  ~{HFetchEnable} (X≈36..356) → connectors only (J7/J93)        ← F4
     │                  ~{HLoadEnable}  (X≈38..358) → U118 inv → LoadEnable
     │                  ~{HCountEnable} (X≈40..360) → U128 inv → CountEnable
     │
     ├─ U21 74LS163 (CP=14M, ~MR=CET=LoadEnable, ~PE=GND ← F1)
     │     2T/4T/8T/16T → U22 74LS253 (sel=CPP, OE=~HLoadEnable ← F2) → PT0
     │        PT0 → U23 74LS163 CP (~MR=LoadEnable sync clear ← F2, ~PE=GND ← F1)
     │              PT1..PT3 → U24 74LS253 (sel=BPP) → LoadPixelData → U30 74LS373 LE ← F7
     │
     └─ U26 74LS163 (CP=14M, ~MR=CET=CountEnable, ~PE=GND)        ← identical topology (F6)
           → U27 (sel=CPP, OE=~HCountEnable) → PT0 → U28 → U29 (sel=BPP) → PixelClock
              PixelClock → U31 74LS163 CP (~PE = HCountEnable via U136, D=1111) ← F5
                         → U33..U39 74LS151 S0 (S1=U31 Q0, S2=U31 Q1)            ← F11

~{HLoad} (no driver, F3) → U78..U81 74LS163 CP → IBA[0..14] → U74/U75 74LS244 (OE=~{BitmapRead}, no driver, F4)
   → BA → U71 CY62256-70 (~CS=GND, ~OE=~{ReadEnable}=~{ExtRead}·~{BitmapRead})
   → D → U77 74LS244 → BD → U139 74LS157 (AlphaGenerator) → BMD → U30 D inputs
```

The window positions come from the decode inputs. All decodes are active-low, and the first match is shown:

| Window | Set (start) | Reset (end) | Latch | Output (via U115) |
|---|---|---|---|---|
| Fetch | U113: X2·X5·¬X7·¬X8·¬X9 → **X=36** | U13b: X2·X5·X6·X8 → **X=356** | U114 | `~{HFetchEnable}` |
| Load | U20: X1·X2·X5·¬X7·¬X8·¬X9 → **X=38** | U112: X1·X2·X5·X6·X8 → **X=358** | U18 (gates 8/11) | `~{HLoadEnable}` |
| Count | U12 (`HStart`): X3·X5·¬X7·¬X8·¬X9 → **X=40** | U13a (`HEnd`): X3·X5·X6·X8 → **X=360** | U18 (gates 3/6) | `~{HCountEnable}` |

So the intended pipeline is: fetch, then load 2 clocks later, then display 2 more clocks later, each window lasting 320 clocks of `14M`.

## 4. Findings

### F1 — `~PE` grounded on every free-running 74LS163 (Critical)

**Path**
- BitmapDataCounter: **U21** pin 9 and **U23** pin 9 are on `GND`.
- BitmapPixelCounter: **U26** pin 9 and **U28** pin 9 are on `GND`.
- The same applies to xycounter **U1–U6** and BitmapAddressRegister **U102**.
- The D0–D3 inputs of all of these are also on `GND`.

**Why it locks up.** With `~PE` low, a 74LS163 loads D on every rising CP edge instead of counting (CEP and CET are ignored). U21 and U26 therefore sit at 0000. Their outputs `2T/4T/8T/16T` never toggle, so `PT0` (U22 Za, U27 Za) is constant. U23 and U28 get no clock, and `LoadPixelData` and `PixelClock` are static. Nothing downstream moves.

```
14M      _|‾|_|‾|_|‾|_|‾|_
U21 Q    0000 0000 0000 0000      (loads D=0000 each edge, ~PE=0)
PT0      ______________________   (never toggles)
LoadPixelData ________________    (stuck)
```

**Proposed change.** Re-tie pin 9 (`~PE`) of U21, U23, U26 and U28 to `+5V`. Also check U1–U6 and U102, which are not part of this path but have the same strap. If a load really was intended there, it needs a real control signal, not GND.

### F2 — Synchronous clear on a gated, tri-stated clock (U23, U28) (Critical; most likely cause of the simulation deadlock)

**Path (BitmapDataCounter)**
- **U22** 74LS253: `OEa` (pin 1) is on `~{HLoadEnable}`, and `Za` (pin 7) drives `PT0`.
- `PT0` goes to **U23** `CP` (pin 2).
- U23 `~MR` (pin 1) is on `LoadEnable`, which is **U118** pin 2, the inverse of `~{HLoadEnable}`.

**Path (BitmapPixelCounter).** The mirror image: **U27** `OEa` is on `~{HCountEnable}`, `PT0` goes to **U28** `CP`, and U28 `~MR` is on `CountEnable` (U128 pin 2).

**Why it locks up.** The 74LS163 clear needs a clock edge while `~MR` is low. `~MR` is low exactly when `~{HLoadEnable}` is high. At those same times U22's output is disabled, so `PT0` floats: it is `Z` in HDL, and reads high in LS hardware. U23 never sees an edge while the clear is requested, so it is never cleared.

- **In simulation**, U23 and U28 start as X, and X+1 is still X. `LoadPixelData` and `PixelClock` stay X for ever. This is the deadlock.
- **In hardware**, U23 and U28 power up at random and keep whatever count they stopped at on the previous line. The phase of `LoadPixelData` relative to the display window then varies from line to line.

```
                 blank (window closed)            | window opens (X≈38)
~HLoadEnable     ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾|____________
LoadEnable(~MR)  ________________________________|‾‾‾‾‾‾‾‾‾‾‾‾   clear requested on the left...
PT0 (U22 Za)     ZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ|_|‾|_|‾|_|‾      ...but no CP edge while ~MR=0
U23 Q            X / stale ------------------------> X / stale+1 ...
```

**Proposed change**
1. Tie **U22** pin 1 (`OEa`) and **U27** pin 1 to `GND`, as U24 and U29 already are. U21 and U26 are already held at 0 by their own `~MR`, so `PT0` is then a clean low during blanking instead of a floating line.
2. Replace **U23** and **U28** with **74LS161**. The pinout is identical, but `~MR` is *asynchronous*, so the clear works without a clock edge. Keep `~MR` on `LoadEnable` and `CountEnable`.

The stronger alternative is to put everything on one clock (see §6, option B).

### F3 — `~{HLoad}` has no driver (Critical)

**Path.** The global label `~{HLoad}` connects only to **U78, U79, U80, U81** `CP` (pin 2) on AddressReguster, and to connector pins **J62**-1 and **J73**-1 (RegisterIO). No IC output drives it anywhere in the design.

**Why it locks up.** The bitmap address counter `IBA[0..14]` never clocks. It never loads the row start (`RA[..]` through `Reload`), never increments, and never clears (`~{VSync}` / `~{RRMR}` on `~MR`). In simulation the address stays undefined, so the RAM output, `BD` and `BMD` are undefined too.

**Proposed change.** Drive `~{HLoad}` from the byte-load event, so the address moves to the next byte right after the current one is captured.
- **Minimal fix:** `~{HLoad}` = NOT `LoadPixelData`, using a spare gate of **U118** (pins 3/4 are free). The 74LS163 then increments on the falling edge of `LoadPixelData`, which is when U30 closes.
- **Better:** see F5 and §6 option B. The address counter clock should be continuous `14M`, with the byte strobe on CEP, so that the reload and clear also work during blanking.

### F4 — `~{BitmapRead}` has no driver; `~{HFetchEnable}` is unused (Critical)

**Path.** `~{BitmapRead}` connects to **U74**/**U75** 74LS244 `OEa`/`OEb` (address buffers `IBA` → `BA`), **U70** 74LS245 `CE`, **U137** pin 5 (74LS08: `~{ReadEnable}` = `~{ExtRead}` · `~{BitmapRead}`, which drives **U71** CY62256 `~OE`), **U83** pin 12 (controlRegisters) and connector **J59**-3. All of these are inputs; none of them drives it.

Meanwhile `~{HFetchEnable}` (U115 pin 8, the X≈36..356 window) goes only to connectors **J7**-4 and **J93**-4.

**Why it locks up.** During display, nothing puts `IBA` onto the RAM address bus or enables the RAM outputs, so `BD` floats. The fetch window was computed but never connected to the memory.

**Proposed change.** Connect `~{BitmapRead}` to `~{HFetchEnable}`, either by placing a `~{BitmapRead}` global label on U115 pin 8 or by renaming one of the two. **Please confirm** that U70 `CE` on `~{BitmapRead}` is intended. As drawn, the host-data transceiver is enabled *while the display reads*, which would put display data onto the host `XD` bus. Host access during the fetch window also needs an arbitration rule. That is outside this review.

### F5 — Synchronous preload, reload and clear on clocks that stop during blanking (High)

The F2 pattern appears again in two more places:

- **U31** (BitmaPixelData): `CP` = `PixelClock`, `~PE` = net `~{MR}` (U136 pin 2, the inverse of `~{HCountEnable}`), D0–D3 = `+5V`. The intent is "preload 1111 during blanking, so the first edge in the window wraps to 0000". After F1 is fixed, U26 is held at 0 during blanking, so `PixelClock` is static. The preload never happens, and U31 starts each line wherever it stopped on the last one. That shifts the bit select by up to 7 pixels per line (X from power-up in simulation).
- **U78–U81**: `~PE` = `Reload` (U104 pin 8, derived from `~{HSync}`) and `~MR` = `~{VSync}` / `~{RRMR}`. Both are synchronous, but the `~{HLoad}` clock will only toggle inside the load window (F3 fix). The row-start reload during HSync and the frame reset during VSync are both missed, so the picture rolls and shears.

**Proposed change.** Clock U31 and U78–U81 from the continuous `14M`, and gate their counting with CEP/CET strobes (§6 option B). As a stop-gap for U31 alone, a 74LS161 with `~MR` on net `~{MR}` gives an asynchronous reset to 0000, which removes the X. The first pixel index is then offset (see F11), which option B fixes.

### F6 — `PixelClock` and `LoadPixelData` run at the same rate (High)

**Path.** The BitmapPixelCounter sheet is a copy of BitmapDataCounter:

| Data side (load) | Pixel side (shift) | Function |
|---|---|---|
| U21 | U26 | 14M prescaler |
| U22 | U27 | CPP select |
| U23 | U28 | second divider |
| U24 | U29 | BPP select |

Both selects use the same inputs (CPP, then BPP choosing `PT3/PT2/PT1/PT0` for BPP=0..3). So `PixelClock` ≡ `LoadPixelData` in frequency, offset only by the 2-clock window difference.

**Why it is wrong.** In BitmaPixelData, the 1 bpp mux **U33** (74LS151, enabled by `Pattern0` = BPP 0 from **U32**) uses select {S2,S1,S0} = {U31 Q1, U31 Q0, `PixelClock`}. It needs 4 `PixelClock` periods to walk 8 pixels, but a new byte arrives every `PixelClock` period. At 1 bpp the display would show bits 0–1 of byte *n*, bits 2–3 of byte *n+1*, and so on. 2 and 4 bpp have the equivalent mismatch.

The data side is the one that is right. `LoadPixelData` = `PT0`·(8/bpp) is the correct *byte* rate when `PT0` is the pixel rate. The pixel side should not divide by BPP.

**Proposed change.** `PixelClock` = `PT0` (CPP-selected only). Remove U28 and U29 from the clock path. Better still, drive the byte load from the shift counter itself, as in §6 option B: one chain, so the phase is correct by construction.

### F7 — U30 is a transparent latch (High)

**Path.** **U30** 74LS373: `LE` (pin 11) = `LoadPixelData`, `OE` = GND, D = `BMD[0..7]`, Q = `D0..D7` into U33–U39.

**Why it fails.** `LoadPixelData` is a square wave, so U30 is transparent for half of every byte period. During that time the shift muxes see the live `BMD` bus. Once F3 is fixed, that bus changes when the address increments and as the RAM settles, so pixels from the *next* byte (or glitch values) are shown mid-byte.

**Proposed change.** Replace U30 with an edge-triggered register.
- **74LS374** is pin-compatible: pin 11 becomes CP (rising edge) and pin 1 stays `~OE`. Clock it on the byte boundary.
- In option B, use a **74LS377** (8-bit D register with clock enable) clocked by `14M`, with `~E` = byte-load strobe.

### F8 — Fixed 2-clock pipeline lead vs a variable byte period: each byte is captured at the end of its slot (High; the "late loading")

**Path.** The viewport windows open at X = 36 (fetch), 38 (load) and 40 (count). That is a fixed 2 × 69.8 ns lead.

The byte period is (8 / bpp) × 2^(CPP+1) × 69.8 ns, which ranges from 2 clocks (8 bpp, CPP 0) to 128 clocks (1 bpp, CPP 3).

**Why it is late.** Assume F1 and F2 are fixed. U23 starts from 0 when the load window opens, and `LoadPixelData` is a *high* bit of U23. Take 1 bpp, CPP 0, where `PT0` = 14M/2 and a byte is 8 `PT0` periods:

```
X (14M clocks)   38   40   42 ... 48 ...      56 ...        64
load window      |‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾
U23 count        0    0    1   ... 4  ...      0(wrap) ...   4
LoadPixelData    _____________________|‾‾‾‾‾‾‾‾‾‾|____________|‾‾‾
U30 latch        holds last byte of PREVIOUS line | transparent | captures byte 0 at X≈56
count window          |‾‾‾‾‾‾‾‾‾ pixels of byte 0 shown X≈40..56 ‾‾‾‾‾‾‾‾‾|
```

Byte 0 is captured at about X=56, when its own display slot is ending. Every later byte is shown while the register still holds the previous one, apart from the transparent half-period of F7. A fixed 2-clock lead cannot fix this, because the lead would need to be at least one byte period, and that is up to 128 clocks.

**Proposed change.**
1. Prime the pipeline: issue one byte-load strobe at the start of the load window (X≈38). The RAM address has been valid since the HSync row reload, so this loads byte 0 and increments the address.
2. After that, load on the shift counter's last-pixel-of-byte strobe (§6 option B). Each byte is then in the display register before its first pixel, and the next byte has a full byte period to arrive from RAM.

### F9 — RAM round-trip vs byte period (Medium; mode-specific)

The budget runs from the address increment (made at the capture edge, as in F3) to data valid at the U30 inputs. Approximate LS maxima:

| Stage | ns |
|---|---|
| Inverter (`~{HLoad}`) | 15 |
| U78 CP→Q, plus carry into U79–U81 | 27 + ~35 |
| U74/U75 74LS244 | 18 |
| U71 CY62256-**70** t_AA | 70 |
| U77 74LS244 | 18 |
| U139 74LS157 | 18 |
| U30 setup | 5 |
| **Total** | **≈ 206** |

Byte period, available time = (8/bpp) × 2^(CPP+1) × 69.8 ns:

| Mode | Byte period | Margin |
|---|---|---|
| 8 bpp, CPP 0 | 140 ns | **−66 ns: fails** |
| 4 bpp CPP 0 / 8 bpp CPP 1 | 279 ns | +73 ns |
| 2 bpp CPP 0 and slower | ≥ 558 ns | ample |

The chain into `LoadPixelData` itself also takes about 104 ns from a `14M` edge (U21 27 + U22 25 + U23 27 + U24 25), more than one `14M` period. That is one more reason to retire the ripple-derived clocks.

**Proposed change.** Either drop or restrict the 8 bpp / CPP 0 mode, fit a faster SRAM (55 ns or better, same footprint), or add a second 74LS374 as a prefetch register so the RAM gets two byte periods. Option B removes the ripple chain from the budget.

**Correction (after review; see §8).** The table above overstates the path. U78–U81 form a *synchronous* 74LS163 cascade, so all address bits change about 27 ns after the same clock edge; the "~35 ns carry" row does not apply. Under option B there is no `~{HLoad}` inverter either. U71 has also since been changed to an IS61C256AL-12TLI (12 ns). The revised path is roughly 27 (U78–U81) + 18 (U74/U75) + 12 (U71) + 18 (U77) + 18 (U139) + ~20 (74LS377 setup) ≈ **113 ns**, inside the 140 ns byte period of 8 bpp / CPP 0. Every mode now passes, so the prefetch 74LS374 is not needed.

### F10 — Window enable generation: latency and decode hazards (Medium; hardware only)

**Path.** X outputs feed the 74LS30/74LS20 partial decodes (U12, U13, U20, U112, U113), then the cross-coupled 74LS00 SR latches (U18, U114), then U115 74LS32, then U118/U128 74LS04, then 74LS163 `~MR`/`CET`.

**Latency.** About 27 + 20 + 30 + 22 + 15 = 114 ns, plus 20 ns of setup, for roughly 134 ns. That is close to two `14M` periods (139.6 ns). The two chains use different gates, so one chain can start a clock later than the other, which jitters the 2-clock offset that F8 relies on.

**Hazards.** At X 255 → 256 (0x0FF → 0x100), X8 rises while X1/X2/X3/X5/X6 fall. The 74LS163 tPLH is shorter than tPHL, so for a few ns every bit of `HEnd` (X3·X5·X6·X8), U13b (X2·X5·X6·X8) and U112 (X1·X2·X5·X6·X8) can be high together. That can reset the count, fetch and load latches at X=256 instead of 356–360. Zero-delay HDL cannot show this.

**Proposed change.** Register the three window signals through a **74LS175** (quad D flip-flop) clocked by `14M`. Better still, replace the SR latches with JK or D flip-flops clocked by `14M`, set and reset by the decodes. This removes the glitches and gives a fixed one-clock latency on both chains.

### F11 — `PixelClock` used as mux select S0 (Medium)

**Path.** **U33–U39** 74LS151 pin 11 (S0) = `PixelClock`, S1 = U31 Q0 (`PT1`), S2 = U31 Q1 (`PT2`).

**Why it fails.** On each rising edge, S0 goes 1 immediately while U31's Q changes about 20 ns later:
- **Glitch.** For one tPD the index is {old Q, 1}, a wrong pixel.
- **Wrong order.** In steady state, the high half-period shows index 2(n+1)+1 and the low half shows 2(n+1), so pixels come out as 1,0,3,2,5,4…

**Proposed change.** Use U31 Q0/Q1/Q2 for S0/S1/S2, and clock U31 once per pixel (§6 option B).

## 5. Minimal changes to unblock the HDL simulation (option A)

These confirm the diagnosis with the fewest edits. They do **not** make the display correct: F6–F11 remain.

1. Pin 9 (`~PE`) → `+5V` on **U21, U23, U26, U28**. Check the same strap on U1–U6 and U102 (F1).
2. **U22** pin 1 and **U27** pin 1 → `GND`. Change **U23** and **U28** to **74LS161** (F2).
3. Drive `~{HLoad}` with NOT `LoadPixelData`, using the spare U118 gate on pins 3/4 (F3).
4. Connect `~{BitmapRead}` to `~{HFetchEnable}` (U115 pin 8), after confirming the U70 `CE` polarity (F4).
5. **U31** → 74LS161 with `~MR` on net `~{MR}` (U136 pin 2), and `~PE` → `+5V` (F5, stop-gap).

## 6. Recommended rework of the pixel data path (option B)

The root cause behind F2, F5, F6, F8, F9 and F11 is the same: **ripple-derived and gated clocks combined with synchronous control inputs.** The standard fix is one clock domain with clock enables.

1. **One clock.** U21, U31, U78–U81 and the display register run from `14M`. Retire the U22→U23→U24 and U26→U27→U28→U29 clock chains. The BitmapPixelCounter sheet becomes unnecessary.
2. **Pixel strobe `PIXEN`.** U21 is the CPP prescaler (`~MR` = `CountEnable`, `~PE` = +5V). Use U22 to select a one-clock strobe every 2^(CPP+1) clocks: Q0 for ÷2, Q0·Q1 for ÷4, Q0·Q1·Q2 for ÷8, TC for ÷16. Each term needs one AND gate (74LS08/74LS21).
3. **Pixel-in-byte counter.** U31 (CP = `14M`, CEP = CET = `PIXEN`, `~MR` = `CountEnable`; a 163 is fine here because its clock runs during blanking). Q0/Q1/Q2 drive S0/S1/S2 of U33–U39.
4. **Byte-load strobe `LOADEN`** = `PIXEN` · last pixel of the byte for the selected BPP. Select it with U24 from {Q0·Q1·Q2, Q0·Q1, Q0, 1} for BPP 0..3. OR in one priming strobe when the load window opens (F8).
5. **Display register.** U30 → **74LS377**: CP = `14M`, `~E` = NOT `LOADEN`, D = `BMD`.
6. **Address counter.** U78–U81: CP = `14M`, CEP = `LOADEN`. Since the clock is continuous, `Reload` (`~PE`) and `~{VSync}`/`~{RRMR}` (`~MR`) now act during blanking (F3, F5). `~{HLoad}` is no longer needed as a clock.
7. **RAM enable.** `~{BitmapRead}` = `~{HFetchEnable}` (F4).
8. **Window flags.** Register `~{HFetchEnable}`, `~{HLoadEnable}` and `~{HCountEnable}` through a 74LS175 on `14M` (F10).
9. **Fastest mode.** For 8 bpp / CPP 0, add a prefetch 74LS374 or a faster SRAM (F9).

Expected timing with option B, for any mode:

```
14M        _|‾|_|‾|_|‾|_|‾|_|‾|_|‾|_ ...
PIXEN      __|‾|_____|‾|_____|‾|____      (every 2^(CPP+1) clocks)
U31 Q      ..6  |  7  |  0  |  1  ..
LOADEN     ________|‾|_______________     (PIXEN while U31 = last pixel)
U30(377) Q  byte n          | byte n+1    (captured on the same edge that U31 wraps to 0)
IBA         n+1             | n+2         (incremented on that edge; RAM has a full byte period)
```

## 7. Not verified / open questions

- **HDL model polarity of `~PE`** (see the note in §2). Please confirm which netlist and part models the simulation used.
- **U70 74LS245 `CE` on `~{BitmapRead}`** (F4): is the host transceiver really meant to be enabled during display reads?
- **2/4/8 bpp muxes.** U34–U39 and U40/U41 (74LS153) were only checked for their S0 wiring, not their full bit mapping.
- **Connectors.** J7, J17, J46, J51, J59, J62, J73 and J93 suggest some signals may be meant to come from another module board. Inside this KiCad project no driver exists for `~{HLoad}` or `~{BitmapRead}`.
- **Delay figures** are approximate LS worst-case values from memory of the TI datasheets. Re-check them against the exact parts and vendor before committing to the F9 margins.

## 8. Applied changes (option B)

Applied with the Konnect MCP server on 2026-12-10, after the user approved option B. **Nothing is committed and the PCB is untouched.** All new parts use the 74xx library and SOIC footprints; new notes on the sheets are red text beginning "OPTION B".

**Rollback.** Before any edit, all 16 `.kicad_sch` files and `DIY-Video.kicad_pro` were copied to `.konnect/rollback/pre-optionB-20261210-202702/`, together with the Konnect snapshot `DIY-Video_pre-optionB_1796934446.pdf`. That copy **predates** the separate change of U71 to the IS61C256AL-12TLI in `bitmapMemory.kicad_sch`. Do not restore `bitmapMemory.kicad_sch` from it unless you also want to undo that swap. Every other sheet can be restored from it file by file.

### 8.1 Edits by sheet

| Sheet | Refs | Change | Nets |
|---|---|---|---|
| `xycounter.kicad_sch` | U1–U6 | `~PE` (pin 9) moved from GND to +5V, joined to CEP (F1) | +5V |
| `AddressReguster.kicad_sch` | U102 | `~PE` moved from GND to +5V (F1) | +5V |
| `AddressReguster.kicad_sch` | U78–U81 | CP moved from `~{HLoad}` (undriven) to `14M` (F3, F5) | 14M |
| `AddressReguster.kicad_sch` | U78 | CET moved from +5V to `LOADEN`; the TC cascade carries the enable to U79–U81 | LOADEN |
| `AddressReguster.kicad_sch` | J62 | Pin 4 (spare) now carries `LOADEN`; pin 1 `~{HLoad}` is left unused | LOADEN |
| `BitmapPixelCounter.kicad_sch` | U26 | `~PE` moved to +5V. Q3/16T label removed; Q3 marked no-connect. TC labelled `TC26` | TC26 |
| `BitmapPixelCounter.kicad_sch` | U27 | OEa moved from `~{HCountEnable}` to GND (F2). Inputs I0..I3 = 2T, T01, T012, TC26 (one-clock pulses every 2/4/8/16 clocks). Za drives `PixelClock` (now PIXEN, a 1-clock-wide enable) | PixelClock |
| `BitmapPixelCounter.kicad_sch` | U28 | Shadow pixel-index counter: CP moved from PT0 to `14M`; CET = `PixelClock`; `~PE` and CEP = +5V; `~MR` = CountEnable (unchanged) | 14M, PixelClock |
| `BitmapPixelCounter.kicad_sch` | U29 | I0..I3 = T123, T12, PT1, +5V (last pixel of the byte for 1/2/4/8 bpp). Za now drives local `LastPix`, not `PixelClock` | LastPix |
| `BitmapPixelCounter.kicad_sch` | U150 (new 74LS08) | T01 = 2T·4T, T012 = T01·8T, T12 = PT1·PT2, T123 = T12·PT3 | — |
| `BitmapPixelCounter.kicad_sch` | U151 (new 74LS08, gates A/B) | LDS = PixelClock·LastPix; Prime = CountEnable·`~{CEd}` | LDS, Prime |
| `BitmapPixelCounter.kicad_sch` | U152 (new 74LS74, unit A) | D = CountEnable, CP = 14M, `~Q` = `~{CEd}` (CountEnable delayed one clock); `~S`/`~R` = +5V | ~{CEd} |
| `BitmapPixelCounter.kicad_sch` | U153 (new 74LS32, gates A/B) | `LOADEN` = LDS + Prime (address advance, including the first-clock prime); DISPLD = LDS + `~{HCountEnable}` | LOADEN, DISPLD |
| `BitmapPixelCounter.kicad_sch` | U128 (spare unit B, pins 3/4) | `LoadPixelData` = NOT DISPLD. **`LoadPixelData` is now active-low** (it drives the 74LS377 `~E`) | LoadPixelData |
| `BitmaPixelData.kicad_sch` | U30 | 74LS373 replaced by 74LS377 (F7). Pin 1 `~E` = `LoadPixelData` (previously GND); pin 11 CP = `14M` (previously LE = `LoadPixelData`) | 14M, LoadPixelData |
| `BitmaPixelData.kicad_sch` | U31 | CP moved from `PixelClock` to `14M`. CET = `PixelClock` (CEP still +5V). `~MR` moved from +5V to `~{MR}` (U136 output; low outside the window). `~PE` moved from `~{MR}` to +5V (F5) | 14M, PixelClock, ~{MR} |
| `BitmaPixelData.kicad_sch` | U33 | S0/S1/S2 = PT1/PT2/PT3 (previously PixelClock/PT1/PT2) (F11) | PT1–PT3 |
| `BitmaPixelData.kicad_sch` | U34, U35 | S0/S1 = PT1/PT2 (previously PixelClock/PT1); S2 stays GND | PT1, PT2 |
| `BitmaPixelData.kicad_sch` | U36–U39 | S0 = PT1 (previously PixelClock) | PT1 |
| `BitmaPixelData.kicad_sch` | J52 | Pin 4 (spare) now carries `14M`; its no-connect flag was removed | 14M |
| `BitmapDataCounter.kicad_sch` | U24 | Za no longer drives `LoadPixelData` (marked no-connect). The U21–U24 chain is retired | — |
| `viewport.kicad_sch` | U154 (new 74LS175) | Registers the U115 outputs on `14M`: D0/D1/D2 = HCE_RAW/HLE_RAW/HFE_RAW (renamed from U115 pins 3/6/8); Q0/Q1/Q2 drive `~{HCountEnable}` / `~{HLoadEnable}` / `~{HFetchEnable}` (F10). `~MR` = +5V, D3 = GND, unused outputs marked no-connect | 14M |
| `viewport.kicad_sch` | U154 Q2 | `~{BitmapRead}` global label added on the same wire as `~{HFetchEnable}`, so U74/U75 OE, U137 and U83 are now driven (F4) | ~{BitmapRead} = ~{HFetchEnable} |
| `bitmapMemory.kicad_sch` | — | Text note only (U70 question, below). No wiring changed on this sheet | — |

### 8.2 How the new path works

Everything is clocked by `14M`; the old ripple clocks now act only as enables.

- U26 is a free-running prescaler, held at 0 outside the count window.
- U27 picks a one-clock **PIXEN** (`PixelClock`) pulse every 2^(CPP+1) clocks.
- U28 and U31 are identical pixel-index counters. Both advance on PIXEN and clear synchronously outside the window.
- U29 flags the last pixel of each byte, chosen by BPP.
- On the PIXEN pulse of the last pixel, LDS:
  - loads the next byte into U30 (74LS377);
  - advances the address counter (`LOADEN`).
- Outside the count window U30 loads every clock, so it already holds byte 0 when the window opens. `Prime` advances the address once on the first window clock, so byte 1 is being fetched while byte 0 is shown.

### 8.3 Step 9 (prefetch register)

**Not fitted.** With the IS61C256AL-12TLI (12 ns) now at U71, and the synchronous address cascade, the read path is about 113 ns against 140 ns at 8 bpp / CPP 0 (see the F9 correction). Every mode passes.

### 8.4 Open questions marked on the sheets (safest choice taken)

1. **Connector pins.** The schematic nets are global, but the module boards do not yet bring these signals out:
   - `14M` to the AddressRegister board (J60 is power only).
   - `14M` to the viewport board (J43 is power only).
   - `LOADEN` and `LoadPixelData` out of the PixelCounter board (J46 has no spare pin).
   - J62-4 on AddressRegister and J52-4 on PixelData were spare and are now used.

   The backplane (RegisterIO) connectors were **not** changed; they need new pins.
2. **U70 CE polarity.** Left as wired. U70 (74LS245) is enabled whenever `~{BitmapRead}` is low, which now means during display fetch. If U70 is the host-side buffer, it probably needs the inverse. Confirm before layout.
3. **`LoadPixelData` polarity changed** from active-high to active-low. The only consumer is U30 on the PixelData board (it now drives the 377 `~E`); the J17 pin on the retired DataCounter board is only a pass-through.
4. **Retired DataCounter board** (U21–U24, U118). It is left in place with `~PE` still grounded. It can be depopulated or removed later.
5. **Unused gates.** U151 C/D, U152 B and U153 C/D are not placed. Their inputs should be tied off at layout; ERC reports these as warnings.
6. **Pixel order.** The 151 muxes keep the original pixel order (pixel 0 = I0). Their select bits now come from U31 Q0..Q2 instead of PixelClock/Q0/Q1.

### 8.5 ERC against the baseline

| | Errors | Warnings | Total |
|---|---|---|---|
| Before (baseline) | 311 | 370 | 681 |
| After | **308** | 376 | 684 |

- **Errors removed (3):** U128 pins 3/4 not connected and not driven (the spare inverter is now used).
- **Warnings removed (1):** the isolated `PT3` label.
- **No new errors.**
- **New warnings (7):**
  - `missing_unit` and `missing_input_pin` for the unplaced spare units of U151, U152 and U153 (6 in total).
  - `multiple_net_names` on the deliberate `~{BitmapRead}` = `~{HFetchEnable}` merge (1).

Not verified:
- No HDL re-simulation has been run against the edited netlist.
- The sheets have not been checked visually in eeschema for overlaps. New parts sit in empty areas, but text notes may sit near existing graphics.

## 9. 8 bpp: load timing and 8-bit direct colour output (applied)

*Review of 2026-12-12 against the working tree. Applied the same day: see §9.6 for what was actually placed, which differs from 9.2/9.3 in a few details (new connectors instead of widened J50/J114).*

### 9.1 Faults found

| # | Fault | Where | Modes affected |
|---|---|---|---|
| F12 | First byte of the line gets only 1 clock (70 ns) to arrive from RAM, against a ~113 ns read path | `Prime` (U151B) fires on the first count-window clock, and at 8 bpp / CPP 0 the first `LDS` comes on the very next clock | 8 bpp, CPP 0 |
| F13 | One address increment too many per line: the `LDS` on the window-close clock also advances the address. U100/U101 capture the counter as the next row start, so every row starts one byte late (diagonal shear). **This is an error in the §8 option B changes.** | U153A `LOADEN` | All |
| F14 | No 8 bpp output: U40/U41 I3a/I3b are tied to GND, U32 `Pattern3` is unconnected, and the colour path is only 4 bits wide | BitmapPixelData, J50/J114, PaletteMultiplexer | 8 bpp |

A cycle-level model of the §8 path (all 16 BPP/CPP combinations) showed F12 as two clocks with unsettled data at 8 bpp / CPP 0, and F13 as *bytes + 1* increments per line in every mode. With the 9.2 changes, every mode gives the right byte and pixel index on every clock and exactly one increment per byte. The exception is 1 bpp / CPP 3, which has 2.5 bytes per line and can't be correct with any wiring.

Found while tracing the colour output, outside 8 bpp:
- `SelPalette0..3` (U62/U63 select inputs) have **no driver**. `BMPalette0..3` reach J114 but go no further.
- U62/U63 74LS138 outputs are active-low, but CD4066 controls are active-high. So 15 of the 16 palette switches are on at once. LS output high (2.7 V min) is also below the CD4066 V_IH at V_DD = 5 V (3.5 V).
- `BlankRGB` (U61) drives nothing.
- U60 (4053) selects `XRGB` on `V0`, which is VSync. `V3` (External) looks like the intended select.

### 9.2 Load timing changes (F12, F13), BitmapPixelCounter sheet

| Part | Change |
|---|---|
| U128 spare inverter (pins 5/6) | `LoadEnable` = NOT `~{HLoadEnable}` |
| U152A D | `CountEnable` → `LoadEnable` (`~{CEd}` becomes the load window delayed one clock) |
| U151B | `Prime` = `LoadEnable` · `~{CEd}`: the first clock of the load window, 2 clocks before the count window |
| U151C (spare) | `LDSg` = `LDS` · `LoadEnable` |
| U153A | `LOADEN` = `LDSg` + `Prime` |
| U151D (spare) | `BLANKLD` = `~{HLoadEnable}` · `~{HCountEnable}` |
| U153B pin 5 | `~{HCountEnable}` → `BLANKLD`: U30 stops loading on its own before the prime, and doesn't start again until the count window has closed |
| J46 and backplane | Carry `~{HLoadEnable}` to this board (it only reaches J7/J93 today). J46 pin 3 is a duplicate GND and could carry it. |

### 9.3 8-bit direct colour (F14)

**Format.** RRRGGGBB: `D7..D5` = red, `D4..D2` = green, `D1..D0` = blue. At CPP 0 the window gives 160 pixels × 200 lines = 32,000 bytes, which fits the 32 KB RAM.

**Approach.** Widen the palette interconnect to 8 bits and build a resistor DAC on the PaletteMultiplexer board. In 8 bpp mode the DAC drives `ISource0..2` directly (the nodes between the palette switches and U60), and the palette switches are all held off. Outside 8 bpp mode the DAC is fully tri-stated, so it puts no load on the palette levels.

**BitmapPixelData board**

| Part | Change |
|---|---|
| U40 I3a / I3b | `D0` / `D1` (were GND) |
| U41 I3a / I3b | `D2` / `D3` (were GND) |
| New nets `BMPalette4..7` | = `D4..D7` straight from U30 |
| U136 spare inverter | `Mode8` = NOT `Pattern3` (U32 O3). `Pattern3` itself is used as `~{Mode8}`. |
| J50 | 4 → 12 pins: `BMPalette0..7`, `Mode8`, `~{Mode8}`, `14M`, GND |

**PaletteMultiplexer board**

| Part | Change |
|---|---|
| J114 | 4 → 12 pins, matching J50 |
| J115 pin 4 (spare) | `~{HCountEnable}` (available on the FrameTiming side at J14-5) |
| New 74ACT574 (output register) | D = `BMPalette0..7`, CP = `14M`, `~OE` = `~{DirectEn}` |
| New 74ACT74 (unit A) | D = `~{HCountEnable}`, CP = `14M`, `~S` = `Mode8`, `~R` = +5V, Q = `~{DirectEn}`. The DAC is enabled only inside the bitmap window, delayed by the same clock as the data. `~S` holds it off outside 8 bpp. |
| New 74ACT125 (3 gates) | Inputs GND, `~OE` = `~{Mode8}`. Each drives one channel's scale resistor low in 8 bpp mode only. |
| DAC, red and green (each) | 499 Ω (MSB), 1.00 kΩ, 2.00 kΩ (LSB) from the 574 outputs, plus 560 Ω to the 125 output, all joined at `ISource0` (R) / `ISource1` (G) |
| DAC, blue | 499 Ω (MSB), 1.00 kΩ (LSB), plus 649 Ω to the 125 output, joined at `ISource2` |
| U62, U63 | 74LS138 → **74HCT238** (same pinout, active-high outputs, CMOS levels into the CD4066s). U62 E1 (pin 4) and U63 E2 (pin 5): GND → `Mode8`, so every palette switch is off in 8 bpp mode. |

**DAC levels** (unloaded, as for the existing unterminated output): red/green 0–3.31 V in 8 steps of 0.47 V; blue 0, 1.10, 2.21, 3.31 V. Full scale matches the 3.3 V top palette level. Source impedance is about 190 Ω (R/G) and 220 Ω (B), before U60.

**Black outside the window.** In 8 bpp mode the 574 is off outside the bitmap window, but the 125 legs stay on, so each `ISource` node is pulled to 0 V through its scale resistor. The border and blanking are black in 8 bpp mode. The palette (and its border colour) isn't used in this mode, which avoids a slow CD4066 handover fighting the DAC at the window edges.

### 9.4 Output timing at 8 bpp / CPP 0 (pixel = 2 clocks = 140 ns)

| Path | Approx. worst case | Budget |
|---|---|---|
| U30 CP→Q (27) + U40/U41 data→Z (25) + 574 setup (3) | ≈ 55 ns | 69.8 ns ✓ |
| `D4..D7`: U30 CP→Q + 574 setup | ≈ 30 ns | 69.8 ns ✓ |
| U154 CP→Q (30) + 74ACT74 setup (3), for `~{DirectEn}` | ≈ 33 ns | 69.8 ns ✓ |
| After the clock edge: 574 CP→Q ≈ 8 ns vs 74 CP→Q + 574 OE ≈ 16 ns | ~8 ns skew at the window edges | — |

Data and enable go through registers on the same `14M` edge, so the window edges and pixel edges line up. The whole 8 bpp image comes out one `14M` clock (70 ns) later than the palette modes, with the window shifted by the same amount. The ACT family is chosen for its fast, matched delays and its rail-to-rail outputs, which the DAC accuracy depends on. ACT inputs take LS levels.

### 9.5 Not verified

- Delay figures are typical datasheet maxima from memory. Check them against the chosen vendors.
- DAC levels assume a high-impedance load after U60. A 75 Ω terminated monitor input needs a buffer, as the existing palette outputs do.
- RAM-to-`BD` bit order was not checked. Any fixed permutation only changes which bits are R, G and B.
- No HDL re-simulation. The cycle model is at the scratchpad path given in the session, not in the repo.

### 9.6 Applied changes

Backup of every sheet, the project file and the symbol library taken before editing: `.konnect/rollback/pre-8bpp-20261212-094857/`.

**BitmapPixelCounter** (paper A4 → A3 to make room)

| Part | Applied |
|---|---|
| U128 pins 5/6 | no-connects removed: in `~{HLoadEnable}`, out `LoadEnable` |
| U152A D | `LoadEnable` |
| U151B | `Prime` = `LoadEnable` · `~{CEd}` |
| U151C (new unit) | `LDSg` = `LDS` · `LoadEnable` |
| U151D (new unit) | `BLANKLD` = `~{HLoadEnable}` · `~{HCountEnable}` |
| U153A | `LOADEN` = `LDSg` + `Prime` |
| U153B pin 5 | `BLANKLD` |
| J46 pin 3 | GND → `~{HLoadEnable}` |
| Notes | 8BPP note added; option-B note updated (U151 C/D no longer spare) |

**RegisterIO**: J104 pin 3 GND → `~{HLoadEnable}` (backplane side of J46-3).

**BitmapPixelData** (paper A4 → A3)

| Part | Applied |
|---|---|
| U40 I3a / I3b, U41 I3a / I3b | `D0`, `D1`, `D2`, `D3` (were GND). Ea/Eb re-grounded with their own GND symbols. |
| U136C | `Mode8` = NOT `Pattern3` |
| **J17** (new, 1×8 header "DirectColour") | 1–4 `BMPalette4..7` (= `D4..D7`), 5 `Mode8`, 6 `~{Mode8}` (= `Pattern3`), 7 `14M`, 8 GND |

J50/J114 are unchanged and still carry `BMPalette0..3`. J17 carries the extra signals instead of widening J50, so the existing connector footprint stays as it is.

**PaletteMultiplexer** (already changed to A3)

| Ref | Part | Connections |
|---|---|---|
| J16 | 1×8 socket, mates J17 | same pinout as J17 |
| U155 | 74ACT574 | D0..D7 = `BMPalette0..7`, CP = `14M`, ~OE = `~{DirectEn}`, Q0..Q7 = `DQ0..DQ7` |
| U156A | 74ACT74 | D = `~{HCountEnable}`, C = `14M`, ~S = `Mode8`, ~R = +5V, Q = `~{DirectEn}`, ~Q n/c |
| U156B | 74ACT74 (spare) | D, C = GND; ~S, ~R = +5V; Q, ~Q n/c |
| U157A/B/C | 74ACT125 | A = GND, ~OE = `~{Mode8}`, Y = `RS0` / `RS1` / `RS2` |
| U157D | 74ACT125 (spare) | A = GND, ~OE = +5V, Y n/c |
| R21, R22, R12, R13 | 499, 1k, 2k, 560 | `DQ7`, `DQ6`, `DQ5`, `RS0` → `ISource0` (red) |
| R14, R15, R16, R17 | 499, 1k, 2k, 560 | `DQ4`, `DQ3`, `DQ2`, `RS1` → `ISource1` (green) |
| R18, R19, R20 | 499, 1k, 649 | `DQ1`, `DQ0`, `RS2` → `ISource2` (blue) |
| C80–C82 | 10 nF | decoupling for U155–U157 |
| U62, U63 | value → **74HCT238** | U62 E1 (pin 4) and U63 E2 (pin 5): GND → `Mode8`. The symbol is still the 74LS138 graphic (identical pinout). |
| J115 pin 4 | no-connect removed | `~{HCountEnable}` |

**Verification.** Netlist re-exported with kicad-cli 10 and every pin of the parts above checked against the tables. ERC on the root: 278 errors / 377 warnings (was 308 / 376 after §8). The new warnings are expected: five "two labels on one net" warnings at J17, where the global names (`BMPalette4..7`, `~{Mode8}`) deliberately sit on the local `D4..D7` / `Pattern3` nets. No new errors on the changed parts. The overlap check finds only existing power symbols sitting on pin ends.

**Still to do on hardware / other boards**
- Backplane: J17 ↔ J16 have no mating path yet (8 new signals between the PixelData and PaletteMux boards). J115 pin 4 needs `~{HCountEnable}` routed to it. J46-3 / J104-3 changed from GND to `~{HLoadEnable}`. Any backplane ground that relied on those pins must be checked.
- PCB: update from schematic. New footprints: U155 SOIC-20W, U156/U157 SOIC-14, R12–R22 0402, C80–C82 0603, J16/J17 1×8 2.54 mm.
- Not fixed (§9.1, outside 8 bpp): `SelPalette0..3` undriven, `BlankRGB` unused, U60 select on `V0`.


## 10. Palette select: bitmap vs border (applied 2026-12-12)

`SelPalette0..3` (U62/U63 select and enable inputs) had no driver. They now come from **U158 (74HCT244)** on PaletteMultiplexer, with each half enabled by the source the priority encoder chose.

**Source decode.** U68 (74LS148, FrameTiming) has inverted outputs, so `VSource` = 7 − input number, and U42 turns that into the active-low lines below. With no input active the 148 gives the same code as I0, so V7 (border) is also the idle state.

| V line (U42) | V0 | V1 | V2 | V3 | V4 | V5 | V6 | V7 |
|---|---|---|---|---|---|---|---|---|
| Source | VSync | HSync | Blank | External | Sprite | **Bitmap** | Tile | **Border** |

(The FrameTiming note numbers these by U68 input, which is the reverse order.)

| Part | Applied |
|---|---|
| U158 half 1 | 1A0..1A3 = `BMPalette0..3`, ~1OE = **V5** |
| U158 half 2 | 2A0..2A3 = `Border0..3`, ~2OE = **V7** |
| U158 1Y/2Y | both halves drive `SelPalette0..3` (one-hot enables, so only one half drives at a time) |
| R23–R26 | 10k pull-downs: `SelPalette` = 0 (palette 0) when neither half is enabled (sync, blank, external, tile, sprite) |
| J18 (1×4 socket "Border") | `Border0..3` from the backplane (RegisterInterface J65 pins 1–4) |
| Hierarchy | new `Border[0..3]` hierarchical label on PaletteMux, a matching sheet pin on the root, and a bus to the ControlRegisters `Border[0..3]` pin (was unconnected) |
| C83 | 10 nF decoupling |

**Timing.** The bitmap index (U30 → U40/U41) and V5 (U154 → U68 → U42) both start from the same 14M edge, about 70–85 ns later, so the border/bitmap switch lands on the right pixel. While U42 changes outputs, both 244 halves can be on for a few ns. The outputs fight briefly, which is harmless for HCT outputs at this duration.

**Open**
- ~~Palette 0 is selected during sync and blank.~~ Resolved in §11: sync and blank now output the dedicated `RGBBlack` source.
- In 8bpp mode U62/U63 are disabled by `Mode8`, so the border stays black (§9.3).
- Tile (V6) and Sprite (V4): add a second 244 on the same `SelPalette` bus when `TPalette`/`SPalette` have drivers.
- `HCE_RAW` = horizontal term + `~{VCountEnable}` (U115B, ViewPort), so V5 is already off on the top and bottom border rows.
- Backplane: J18 needs routing to J65 pins 1–4. RegisterInterface doesn't export `Border[0..3]` on the root.

## 11. Dedicated black source for sync and blank (applied 2026-12-12)

U60 (4053) chose between XRGB and ISource on V0 alone. HSync and Blank therefore output whatever palette was selected (palette 0 through R23–R26), not a known black. U60 is replaced by three **74HC4051** 8:1 analog muxes on PaletteMultiplexer, one per channel:

| Part | Channel | Common (pin 3) |
|---|---|---|
| U159 | R | `RGB0` |
| U160 | G | `RGB1` |
| U161 | B | `RGB2` |

**Select.** S0..S2 = `VSource0..2`. U42 decodes the same code, so the 4051 channel number equals the V number. ~E is tied low.

| Ch | 0 VSync | 1 HSync | 2 Blank | 3 External | 4 Sprite | 5 Bitmap | 6 Tile | 7 Border |
|---|---|---|---|---|---|---|---|---|
| Input | `RGBBlack` | `RGBBlack` | `RGBBlack` | `XRGBn` | `ISourcen` | `ISourcen` | `ISourcen` | `ISourcen` |

**`RGBBlack`** is a dedicated net, tied to GND through **R27 (0R)**. It is separate from palette 0 and from the DAC, so sync and blank give a defined black whatever the palette holds. To set a black or blanking level other than 0 V (for example a pedestal), fit a resistor or divider at R27.

**Other parts.** C84–C86 decouple the muxes. VEE = GND (single supply; signals 0–3.3 V).

**Timing.** The 4051 select-to-output delay is about 20–40 ns at 5 V. The select comes from the same `VSource` lines as U42, so the switch to black lines up with the palette switch to within one pixel (70 ns). An on-resistance of about 70 Ω in series with the DAC node is the same order as the 4053 it replaces.

**Removed.** U61 (74LS21, `BlankRGB`) was redundant with the 4051 and has been deleted: units 1 and 3 on PaletteMultiplexer with their V0–V2 labels and power, and the spare unit 2 with its no-connects on the root. Palette 0 is now free to be any colour. ERC is unchanged at 22 errors (all pre-existing), and the netlist has U60 removed with each channel on the nets shown above. Backup: `.konnect/rollback/pre-blackmux-20261212-142118/`.

## 12. Full-design timing and multiplexing review (2026-12-12)

*Review only; no schematic changes. Source: KiCad netlist export of commit `f211e25`, plus a direct read of `Interface0.kicad_sch` (see F26). Delay figures are approximate LS/HC worst-case values, as in §1.*

### 12.1 Summary

| # | Fault | Where | Severity |
|---|---|---|---|
| F15 | X/Y position counters are ripple-clocked from TC, but their clear is synchronous: only U1/U4 reset, and the upper stages step one count early | PositionCounters U1–U6 | Critical — **fixed, §12.4** |
| F16 | Video connector sync pins are not connected: J1-7 `/HSync` and J1-9 `/VSync` are single-node nets | Root J1 | Critical — **fixed, §12.5** |
| F17 | Row start never advances: the address counter is reloaded from `RA` before U100/U101 capture `IBA` as the next row start, and the reload also holds the counter for the whole of every repeated line | BitmapAddressRegister U104, U100/U101, U78–U81 | Critical — **fixed, §12.6** |
| F18 | Row-repeat decode gives 2/3/5 lines instead of 2/4/8, and RR = 0 (1 line) never ends a row (U105 O0 unconnected) | BitmapAddressRegister U105, U106 | High — **fixed, §12.7** |
| F19 | No arbitration between host and display access to the RAM; host strobes are not qualified by a memory select (`~{IntMem}` is computed but unused) | BitmapMemory, ControlRegisters U83 | High — **fixed, §12.8** |
| F20 | Half-buffer enables on the wrong strobe: U77 1OE = `~{ExtAdd}` (should be `~{ExtWrite}`), U82 1OE = `~{ExtAdd}` (should be `~{ExtRead}`) | BitmapMemory U77, U82 | High — **fixed, §12.8** |
| F21 | Palette switching is too slow for 2-clock (140 ns) pixels, and the unregistered `SelPalette` bus glitches the 238 decode | PaletteMultiplexer U158 → U62/U63 → CD4066 | High (palette modes at CPP 0) — **fixed, §12.9** |
| F22 | Host page bits are undriven: `PageSize0/1` and `PagedA13/14` on ControlRegisters are not joined to the J63 register nets, so `Page13`/`Page14` sit high and the host reaches only the top 8 KB | ControlRegisters U90, U25 | High — **fixed, §12.10** |
| F26 | U121 Q0/Q1 and U122 Q0/Q1 both drive the labels `C0`/`C1` (two LS163 outputs shorted) | DragonInterface (`Interface0.kicad_sch`) | High — **fixed in fd052d1, §12.14** |
| F23 | Text mode: the first character of each line is captured before the font ROM output is valid | AlphaGenerator U138 vs the viewport fetch window | Medium — **fixed, §12.11** |
| F24 | PAL vertical window is 210 lines (72–282), not 200. At 8 bpp / CPP 0 that is 33,600 bytes, so the bottom 5 rows wrap to the start of RAM | ViewPort U16 | Medium — **fixed, §12.12** |
| F25 | Sync and blank are SR latches set and reset from unregistered partial decodes (the F10 pattern, which §8 fixed only for the viewport) | FrameTiming U59, root U66 | Medium — **fixed, §12.13** |
| F27 | Sync and geometry outside nominal: HSync 52 clocks (3.6 µs), VSync 33 lines (≈2.1 ms), line length 917 clocks for both NTSC and PAL, and the window at X 40–360 is at the far left of the visible line | FrameTiming, ViewPort | Medium — **fixed (line length kept), §12.15** |
| F28 | `~{Border}` is inverted (U69 NAND, then U127 inverter): it is asserted whenever another source is active. Harmless, because U68 gives the border code when no input is active | FrameTiming U69/U127 | Low — **fixed, §12.16** |

**Checked and correct:**
- Pixel mux bit mapping in all modes: MSB-first, U33–U41.
- Priority order at U68 and the 4051 channel mapping.
- NTSC vertical window: 200 lines, 47–247.
- First bitmap byte of a line at 8 bpp: about 108 ns needed against 140 ns available.
- The registered horizontal window (U154).

### 12.2 Details and fixes

**F15 — position counters.**
- **As wired:** U2 CP = U1 TC, U3 CP = U2 TC, U4 CP = `ResetX` (U8), U5/U6 CP = TC of the stage before. All `~MR` pins are synchronous.
- **Reset fails:** when `~{ResetX}` goes low at X = 916, only U1 (clocked by `14M`) clears. U2/U3 get no clock edge, so X goes from 0x394 to 0x390 and keeps counting.
- **Early step:** the upper stages also advance when the stage below reaches 15, not when it wraps, so X reads N+16 for one clock in every 16. Y has the same faults.
- **Fix, X:** all six CP = `14M`, TC → CET down each chain (the standard synchronous cascade).
- **Fix, Y:** U4 CET = `ResetX` (the one-clock line-end pulse). Y `~MR` = `~{ResetY}` OR `~{ResetX}`, using a spare 74LS32 gate (U9 C/D or U19 B), so Y clears only on the last clock of the last line.

**F16 — sync output.** Connect `~{HSync}`/`~{VSync}` to J1-7/J1-9 through a buffer (74HCT244 or an ACT gate, with 47–68 Ω series resistors). Both are active-low, which suits most RGB monitors. A TV/SCART input needs composite sync: AND the two signals.

**F17 — row start.**
- **Reload:** Reload (U104B) = `~{HSync}`·`~{RC0}`·`~{RC1}`·`~{RC2}`. So `~PE` is low during every HSync, and for the whole line whenever RC ≠ 0.
- **Capture:** U100/U101 clock on the rising edge of `~{RRMR}`, which follows U102 at the end of HSync. By then the counter has already been reloaded with `RA`, so `RA` captures itself.
- **Fix part 1:** U78–U81 `~PE` = `~{HSync}` only.
- **Fix part 2:** U100/U101 CP = `HBlank`·`LastRow`, where `LastRow` = NOT `~{RRMR}`. The capture then happens at X = 804, after the window closes and before HSync reloads. `~{RRMR}` already includes `~{VSync}`, so `RA` = 0 is captured during VSync. U102 stays as it is.

**F18 — repeat decode.**
- **Faults:** `~{Reset4}` decodes only RC1 (first true at RC = 2) and `~{Reset8}` only RC2 (RC = 4). U105 O0 is not connected.
- **Fix:** end a row at RC = 0 / 1 / 3 / 7. That means `~{Reset1}` = O0, `~{Reset4}` = O2 + NAND(RC0, RC1) and `~{Reset8}` = O3 + NAND(RC0, RC1, RC2). U104A then needs a fifth input, or a 74LS20/30.
- **Text mode:** 8-line text needs this, because `RC0..2` are the font row address.

**F19 — host vs display.**
- **Address clash:** `~{ExtAdd}` = `~{ExtRead}`·`~{ExtWrite}`, raw from J4. If the host accesses the RAM inside the fetch window (X ≈ 37–357 on 200 of the lines), U72/U73 and U74/U75 both drive `BA`.
- **Writes:** `~WE` can strobe at the display address.
- **Bus pollution:** unless the host board already decodes these strobes to this device, every host bus cycle also reaches the RAM, and U82 drives the host data bus on every host read.
- **Fix, select:** gate the strobes with the memory select (`DevSel0`, as `~{IntMem}` was apparently meant to do).
- **Fix, arbitration:** either allow host access only while `~{BitmapRead}` is high (and stall the host, or let it accept snow), or time-slice the RAM. At 12 ns it can serve both within one 70 ns clock.

**F20.** Rewire U77 pin 1 to `~{ExtWrite}` and U82 pin 1 to `~{ExtRead}`. As drawn, U77a fights the RAM outputs on host reads, and U82a fights the host's data bus on host writes.

**F21 — palette speed.**
- **Path:** U30 CP→Q 27 + U31→151 select 38 + 153 25 + U158 18 + 238 30 + CD4066 control-to-on 70–140 (at V_DD = 5 V) ≈ 140 ns typical, 280 ns worst. That is against a 140 ns pixel at CPP 0.
- **Side effects:** the 4066 on/off overlap briefly ties two palette levels together. The 238 decodes intermediate codes while `SelPalette` bits change at different times.
- **Fix:** register `SelPalette0..3` (74HCT574 on `14M`, after U158), so every bit changes together. Then either restrict palette modes to CPP ≥ 1 (280 ns pixels), or later replace the 4066 bank with a palette RAM and DAC like the 8 bpp path.

**F22.**
- **Fault:** `/ControlRegisters/PageSize0..1` and `PagedA13..14` have no driver; the register values are on separate `/RegisterInterface/` nets at J63. The same applies to `~{SelectRegister5}`, `~{ClkExtRead}` and `~{ClkExtWrite}`.
- **Result:** floating LS inputs read high, so `Page13` = `Page14` = 1.
- **Fix:** carry these signals into the ControlRegisters sheet through hierarchical pins.

**F23.**
- **Fault:** U30's last pre-window load is 2 clocks after `~{BitmapRead}` goes low. RAM → U70 → `BD` → KM28C64A (150–250 ns) → U139/U140 needs about 360 ns.
- **Fix:** open the fetch window earlier. Dropping X2 from the U113 set decode makes it X = 32, which gives 6 clocks (420 ns). The other bytes of the line have at least 16 clocks at 1 bpp and are fine.

**F24.** Change the PALVEnd decode from Y1·Y3·Y4·Y8 (282) to Y4·Y8 (272), giving a 200-line window. Or centre it, for example at 56–256.

**F25.**
- **Fault:** after F15 the counters are synchronous, but the decode gates still skew. That can glitch the cross-coupled NAND latches and cause sync jitter.
- **Fix:** register `~{HSync}`, `~{VSync}` and `~{Blank}` on `14M` with a 74LS175. U154 D3 is spare, which covers one of them.

**F26.**
- **Fault:** U122 Q0/Q1 carry the labels `C0`/`C1`, the same as U121. This is probably a copy-paste error and they were meant to be `C4`/`C5`.
- **Other ERC errors on this sheet:** U121 `~MR` and IC26 CA1/CB2 have no driver.
- **Netlist gap:** the DragonInterface parts are missing from the kicad-cli netlist export. Check the sheet's symbol instances before updating the PCB.

**F27.**
- **HSync:** NTSC calls for 4.7 µs (67 clocks); here it runs X 820–872.
- **VSync:** standard is 3 lines. Here it starts on the last line and runs to Y5 (Y = 32).
- **NTSC line:** 910 clocks is nominal. It would need its own X reset decode selected by `Format`.
- **Picture position:** the window covers 320 of about 800 visible clocks and starts 2.8 µs after blanking ends, so on a TV much of the left edge falls in overscan. Centring it means moving the U12/U13/U20/U112/U113 decodes.

### 12.3 Not checked

- The backplane routing between module connectors, beyond the items already listed in §8.4 and §10.
- The register-block boards (separate KiCad project) and PaletteGenerator levels.
- No HDL re-simulation. F15 and F17 would each stop a correct raster on real hardware, so they should be fixed before simulating again.

### 12.4 Applied: F15 (2026-12-12)

Backup of every sheet and the project file: `.konnect/rollback/pre-F15-20261212-151911/`. Only `xycounter.kicad_sch` changed.

| Part | CP | CEP | CET | `~MR` |
|---|---|---|---|---|
| U1 (X0–3) | `14M` (unchanged) | +5V | +5V | `~{ResetX}` |
| U2 (X4–7) | `CX0` → **`14M`** | +5V → **`CX0`** (U1 TC) | +5V | `~{ResetX}` |
| U3 (X8–11) | `CX1` → **`14M`** | +5V → **`CX0`** | +5V → **`CX1`** (U2 TC) | `~{ResetX}` |
| U4 (Y0–3) | `ResetX` → **`14M`** | +5V → **`ResetX`** | +5V | `~{ResetY}` → **`~{ClrY}`** |
| U5 (Y4–7) | `CY0` → **`14M`** | +5V → **`ResetX`** | +5V → **`CY0`** (U4 TC) | → **`~{ClrY}`** |
| U6 (Y8–11) | `CY1` → **`14M`** | +5V → **`ResetX`** | +5V → **`CY1`** (U5 TC) | → **`~{ClrY}`** |
| U9C (spare 74LS32, moved onto the sheet) | — | — | — | `~{ClrY}` = `~{ResetY}` + `~{ResetX}` |

**Carry scheme.** This is the look-ahead form from the '163 datasheet. The first stage's TC (or `ResetX` for Y) goes to every later stage's CEP. Each later stage's TC, which no longer depends on that fast enable, goes to the next stage's CET.

**Critical path.**
- X: U1 CP→TC (35 ns) + CEP setup (20 ns) = 55 ns against a 69.8 ns clock.
- Y: U1 CP→Q (27) + U10 (20) + U8D (15) + CEP setup (20) ≈ 82 ns worst case, about 52 ns typical. The worst case is over one clock. U10 and U8 are now specified as **74ALS30** and **74ALS04** (Value field only; same pinout and LS symbols): U1 CP→Q (27) + U10 ALS (≈12) + U8D ALS (≈11) + CEP setup (20) ≈ 70 ns worst case. That is level with the 69.8 ns clock, and about 45 ns typical. For guaranteed worst-case margin, register `ResetX` instead.

**Y clear.** Y now clears only on the last clock of the last line (`~{ResetY}` and `~{ResetX}` both low), the same clock that wraps X. `~{ResetY}` still drives U59 (VSync) and the connectors unchanged.

**Checks.**
- **Netlist:** every pin above is on the stated net.
- **Cycle model:** X counts 0–916 (917 clocks a line). Y counts 0–261 (NTSC) and 0–311 (PAL), with every line present and a clean wrap.
- **ERC:** 22 errors, unchanged and all pre-existing. The only item on this sheet is the existing `Format` label warning.

### 12.5 Applied: F16 (2026-12-12)

Backup of every sheet and the project file: `.konnect/rollback/pre-F16-20261212-153147/`. Only the root sheet `DIY-Video.kicad_sch` changed.

| Part | Connection |
|---|---|
| U162 74HCT244 (SOIC-20W), new | 1A0 (pin 2) = `~{HSync}`, 1A1 (pin 4) = `~{VSync}` (global labels). `~1OE`, `~2OE` and the unused inputs 1A2, 1A3 and 2A0–2A3 go to GND. The unused outputs (1Y2, 1Y3, 2Y0–2Y3) are no-connect. |
| R28 68 Ω (0603), new | 1Y0 (pin 18) → `~{HSyncOut}` → J1-7 |
| R29 68 Ω (0603), new | 1Y1 (pin 16) → `~{VSyncOut}` → J1-9 |
| C87 10 nF (0603), new | U162 decoupling, +5V to GND |
| J1 pin labels | `HSync` → `~{HSyncOut}`, `VSync` → `~{VSyncOut}` |

**Output.** The connector carries separate syncs, both negative-going: H 4.75 µs (X 597–664) and V 3 lines (the last line and lines 0–1; see §12.15, originally about 3.6 µs at X 820–872 and `~{ResetY}` to Y5). The HCT input threshold accepts LS levels. The buffer adds about 15–20 ns, the same on both sync lines, and nothing else is loaded by J1. A TV or SCART input needs composite sync, which is the AND of the two signals (low when either is low). That is not fitted. J1 pins 17 and 19 are unused (no-connect), so composite sync could go on pin 17 using a spare AND gate if wanted. Sync widths and geometry were changed by F27 (§12.15).

**Checks.**
- **Netlist:** `~{HSync}` and `~{VSync}` now each include a U162 input. J1-7 is `R28–J1` and J1-9 is `R29–J1`. The old single-node `/HSync` and `/VSync` nets are gone.
- **ERC:** 22 errors, unchanged and all pre-existing; 325 items in total, down from 327 because the two dangling J1 labels are gone.

### 12.6 Applied: F17 (2026-12-12)

Backup of every sheet and the project file: `.konnect/rollback/pre-F17-20261212-154143/`. Changed: `AddressReguster.kicad_sch` (BitmapAddressRegister) and one label on `RegisterIO.kicad_sch`.

| Part / net | Before | After |
|---|---|---|
| U78–U81 `~PE` | `Reload` = `~{HSync}`·`~{RC0}`·`~{RC1}`·`~{RC2}` (U104B) | **`~{HSync}`**: `RA` is loaded on every line, during HSync only |
| U104B (74LS21) | drives `Reload` | output no-connect, inputs left as drawn; free for F18 |
| U100/U101 CP | `~{RRMR}` (rising at the end of HSync, after the reload) | **`RowCap`** |
| U163A 74LS02 (SOIC-14), new | — | `RowCap` = NOR(`~{HBlank}`, `~{RRMR}`) = HBlank · last row |
| U163B–D | — | spare, inputs to GND, outputs no-connect |
| J62-1 / J73-1 | `~{HLoad}` (no driver, unused since §8) | **`~{HBlank}`**, so the board receives HBlank from the root latch (U66) |

**Sequence on each line.**
1. **Window (X ≈ 36–360):** the address counter counts from `RA` with `LOADEN`.
2. **X = 804:** `~{HBlank}` falls. On the last line of a row (`~{RRMR}` low), `RowCap` rises and U100/U101 capture `IBA`, which is the address after the row's last byte and so the next row's start. On other lines `RowCap` stays low and `RA` is unchanged.
3. **X = 820–872 (HSync):** `~PE` is low, so the counters load `RA` on each 14M edge. That is the old start for a repeated line and the new start after a last line.
4. **X = 872:** U102 counts, or clears on the last line (unchanged).

`LOADEN` is idle from the end of the window to X = 804, so `IBA` is stable at the capture. `RA` is settled about 16 clocks before the HSync load.

**VSync.** `~{RRMR}` is low during VSync, so `RowCap` fires on every VSync line while U78–U81 are held clear by `~{VSync}`. That captures `RA` = 0, and the first line after VSync loads 0.

**Harmless extra edge.** When `~{RRMR}` falls at X = 872 (entering a row's last line) while `~{HBlank}` is still low, `RowCap` rises once more. `IBA` equals `RA` at that point, so it captures the same value.

**Checks.**
- **Netlist:** U78–U81 pin 9 are on `~{HSync}`. `RowCap` = U163.1, U100.11, U101.11. `~{RRMR}` = U104.6, U102.1, U163.3, J61.1. `~{HBlank}` now includes J62.1, J73.1 and U163.2, and `~{HLoad}` is gone.
- **Line model:** with 40 bytes a row, the row start advances by 40 each row for 1, 2, 3 and 5 lines a row (the current F18 decode). Every repeated line restarts at the same address.
- **ERC:** 22 errors, unchanged and all pre-existing. 324 items in total, down from 325.

**New observation (for F18), fixed in §12.7.** U102 is cleared only during VSync (Y 0–4). The window opens at Y 47 (NTSC), 42 lines later, so the row counter's phase at the first visible line is 42 mod (lines a row). With 4 or 8 lines a row (after F18), the first row would be 2 lines short. With text mode, the first character row would start at font row 2. The fix is to hold U102 clear until the vertical window opens, not just during VSync (e.g. drive U104A pin 1 from the vertical window enable instead of `~{VSync}`). That would also make `RA` capture 0 for every line above the window. Not changed here.

### 12.7 Applied: F18 and first-row alignment (2026-12-12)

Backup of every sheet and the project file: `.konnect/rollback/pre-F18-20261212-162550/`. Only `AddressReguster.kicad_sch` (BitmapAddressRegister) changed. No new packages: every gate below was already on the board as a spare.

**Row-end decode.** A row now ends at RC = 0 / 1 / 3 / 7 for RR = 0 / 1 / 2 / 3, giving 1 / 2 / 4 / 8 lines a row. All terms are active-low into U104A, so `~{RRMR}` goes low (end of row, U102 clears) when any of them is low.

| Term | Gates | Low (end of row) when |
|---|---|---|
| `~{Reset1}` | U105 O0 (was no-connect) | RR = 0 (every line) |
| `~{Reset2}` | U106A = O1 + `~{RC0}` (unchanged) | RR = 1 and RC = 1 |
| `~{Reset48}` | U163D = NOR(Reset4, Reset8) | either of the two below |
| Reset4 (active high) | U163B = NOR(U106B, `~{RC0}`), with U106B = O2 + `~{RC1}` | RR = 2 and RC = 3 |
| Reset8 (active high) | U163C = NOR(U106C, `~{RC01}`), with U106C = O3 + `~{RC2}` and U106D: `~{RC01}` = `~{RC0}` + `~{RC1}` | RR = 3 and RC = 7 |
| `~{VHold}` | U103E = NOT `~{VCountEnable}` | outside the vertical window |

U104A inputs: pin 1 `~{VHold}` (was `~{VSync}`), pin 2 `~{Reset2}`, pin 4 `~{Reset48}` (was `~{Reset4}`), pin 5 `~{Reset1}` (was `~{Reset8}`). U106B/U106C outputs are renamed `~{Reset4a}`/`~{Reset8a}`. U106D and U103E were drawn off the page with no-connect flags; they are now on the sheet in use. U163B–D were the F17 spares that had their inputs tied to GND.

**First-row alignment.** `~{VHold}` keeps U102 clear on every line outside the vertical window, not just during VSync. `~{VCountEnable}` changes at the start of a line, when Y changes. So on the last line above the window it is still high at X = 872, U102 clears, and the first window line starts at RC = 0. This works for NTSC (window Y 47) and PAL (Y 72) alike. The same hold keeps `RowCap` firing on every line above the window, so `RA` stays at the address left by VSync (0), on the assumption that `LOADEN` is idle outside the window (it is gated through `~{VCountEnable}`, §10). `~{VSync}` is no longer needed in this term, because VSync lies outside the window. It still clears U78–U81.

**Timing.** The decode only has to settle between U102 changing (X = 872, end of HSync) and its use at X = 804 on the next line (`RowCap`) and X = 872 (U102 synchronous clear). The longest path, U102 → U103 → U106D → U163C → U163D → U104A, is about 80 ns against roughly 60 µs.

**Text mode.** With RR = 3, RC0–2 run 0–7 on every character row, starting at 0 on the first line of the window. So the font ROM row address is correct from the top.

**Also fixed.** J62-4 still had a no-connect flag from before §8 moved `LOADEN` onto it. The flag was removed (ERC `no_connect_connected` warning).

**Checks.**
- **Netlist:** every pin above is on the stated net. `~{RC0}` = U103.2, U106.2, U106.12, U163.6, U104.10; `~{RC01}` = U106.11, U163.9; `~{Reset48}` = U163.13, U104.4; `~{Reset1}` = U105.15, U104.5; `~{VHold}` = U103.10, U104.1.
- **Gate-level line model (drawn logic):** for RR = 0–3, in both NTSC (window 47–246) and PAL (72–281), the first window line has RC = 0 and `IBA` = 0. Each row lasts 1 / 2 / 4 / 8 lines, every line of a row starts at the same address, and the row start advances by one row of bytes. The PAL window is 210 lines (F24), so its last row is partial at 4 and 8 lines a row.
- **ERC:** 22 errors, unchanged and all pre-existing. 324 items in total, the same as after F17.

### 12.8 Applied: F19 and F20, host access by cycle stealing (2026-12-12)

Backup of every sheet and the project file: `.konnect/rollback/pre-F19-20261212-164638/`. Two sheets changed: `bitmapMemory.kicad_sch` and `BitmapPixelCounter.kicad_sch`. Both were moved from A4 to A3 to make room. Nothing on them moved; the new parts sit in the added space on the right.

**Scheme.** The RAM is shared one 14M clock at a time. A host request is synchronised to `14M` and given one free clock (a "slot"). A clock is free when the 14M edge that ends it does not load U30. U30 only samples the RAM at those edges, so the display never sees a host cycle and there is no snow. The host address and data are presented only during the slot. Read data is latched and held for the host until the end of its access.

**Look-ahead (BitmapPixelCounter).** The slot is registered, so it has to be decided one clock ahead. That means knowing, before edge n, whether edge n+1 is a load edge.

| Part | Function |
|---|---|
| U170 74F163 (new) | Lead counter. CP = `14M`, CEP = CET = `~MR` = +5V, `~PE` = `CountEnable`, D = 0001. Loads 1 while U26 is held at 0, then counts with it, so U170 = U26 + 1 at all times |
| U171A/B 74F08 (new) | `L01` = LQ0·LQ1, `L012` = L01·LQ2 |
| U27 half b (was spare) | I0b–I3b = LQ0 / `L01` / `L012` / LTC, selected by CPP like half a. OEb = GND. Zb = `NextPix`, the PIXEN that U26 will have after the next edge. U27 changed to 74F253 for speed |
| U171C | `NextPixCE` = `NextPix`·`CountEnable` (no pixel edge when the counter is held) |
| U172A 74F02 (new) | `FetchPre` = NOR(`~{BitmapRead}`, `LoadEnable`): fetch window open, load window not yet. That covers the last free-load of U30 before the window (BLANKLD), which holds the first byte |
| U172B | `NextFree` (global) = NOR(`NextPixCE`, `FetchPre`) |
| U171D, U172C/D | Spare, inputs to GND |

`LastPix` is ignored, so every pixel edge is treated as a load. At 8 bpp that is exact; at 1/2/4 bpp it gives up some free clocks and costs nothing else. Outside the fetch window every clock is free.

**Arbiter (BitmapMemory).**

| Part | Function |
|---|---|
| U175A/B 74F32 (new) | `~{HRd}` = `~{ExtRead}` + `DevSel0`, `~{HWr}` = `~{ExtWrite}` + `DevSel0`. This is the memory select of F19: only strobes with DevSel0 (U107 O1, active low) reach the RAM |
| U137C (was spare) | `~{HReq}` = `~{HRd}`·`~{HWr}` |
| U173 74F175 (new), CP = `14M` | Q0: first sync stage. ~Q1 = `HReqS2` (request, second stage). Q2/~Q2 = `HSlot`/`~{HSlot}`. Q3/~Q3 = `HDone`/`~{HDone}` |
| U177A 74F21 (new) | D2 = `HReqS2`·`~{HSlot}`·`~{HDone}`·`NextFree` |
| U176C 74F32 (new) + U137D | D3 = `HReqS2`·(`HSlot` + `HDone`): set after the slot, held until the strobe ends, so each access gets exactly one slot |
| U175C/D | `~{SlotRd}` = `~{HSlot}` + `~{HRd}`, `~{SlotWr}` = `~{HSlot}` + `~{HWr}` |
| U176A | `~{DispEn}` = `~{BitmapRead}` + `HSlot` |
| U176B | `~{WE}` = `~{SlotWr}` + `14M`: low in the second half of a write slot only |
| U178 74LS377 (new) | Read latch. D = RAM data bus, CP = `14M`, `~E` = `~{SlotRd}`. Outputs `RD0`–`RD7` |
| U177B, U176D | Spare, inputs to GND |

**Rewired enables.**

| Pin(s) | Was | Now |
|---|---|---|
| U72/U73 OEa/OEb (host address) | `~{ExtAdd}` | `~{HSlot}` |
| U74/U75 OEa/OEb (display address) | `~{BitmapRead}` | `~{DispEn}` |
| U71 `~OE` via U137B | `~{ExtRead}`·`~{BitmapRead}` | `~{DispEn}`·`~{SlotRd}` (off during write slots) |
| U71 `~WE` | `~{ExtWrite}` | `~{WE}` |
| U77 pin 1 / pin 19 (host → RAM data) | `~{ExtAdd}` / `~{ExtWrite}` | `~{SlotWr}` / `~{SlotWr}` (F20) |
| U82 inputs | RAM data `D0`–`D7` | latch `RD0`–`RD7` |
| U82 pin 1 / pin 19 (RAM → host data) | `~{ExtAdd}` / `~{ExtRead}` | `~{HRd}` / `~{HRd}` (F20) |

`~{ExtAdd}` is no longer used on this sheet. J59-2 still carries it, because ControlRegisters U83 uses it. `~{IntMem}` (U83C) is still unused and could now be removed. Values changed: U72–U75 to 74F244, and U70 to 74F245.

**Timing (worst case, data sheet maximums).**
- **Look-ahead to slot register:** U170 CP→Q 9 + two F08 stages 13 + F253 9 + F08 7 + F02 7 + F21 7 + F175 setup 3 ≈ 55 ns, against 70.
- **Display address back after a slot:** F175 9 + F32 6 + F244 enable 8 + RAM 12 + F245 7 + U30 (LS377) setup 20 ≈ 62 ns, against 70. That is why U70 and U72–U75 are F parts. U30 as a 74F377 would add margin.
- **Host read:** F175 9 + F244 8 + RAM 12 + LS377 setup 20 ≈ 49 ns; RAM `~OE` path (F32 + LS08 20 + 6) ≈ 41 ns.
- **Host write:** the address is valid about 17 ns into the slot and `~WE` falls at mid-slot (35 ns). U77 (LS244, 30 ns enable) has data valid by about 40 ns, ahead of the `~WE` rise at 70 ns.
  - **Hold:** `~WE` rises at the 14M edge through one F32 gate (≤ 6 ns). The display address only replaces the host address after F175 + F32 + F244 enable (≥ about 8 ns minimum). The IS61C256 needs 0 ns address hold. The margin is a few nanoseconds, so keep the 14M trace to U176 short.

**Cycle model (`arb19.py`).** The model runs the display load sequence (U26/U28 counts, PIXEN, LastPix, BLANKLD, the fetch/load/count windows at X 36/38/40–356/358/360) against the arbiter equations above. It covers every CPP and BPP and every request phase across a line. An 8-clock strobe stands for E high at 0.89 MHz.
- **Snow:** the only U30 capture that falls in a slot is the BLANKLD at the end of X = 36, the first clock of the fetch window, which the protected BLANKLD at X = 37 overwrites. So no displayed byte is ever disturbed.
- **Latency, from strobe to read data latched:** 4 clocks typically (2 for sync, 1 for the decision, 1 for the slot). The worst case is 6 clocks (≈ 420 ns), when a request arrives just as the fetch window opens at CPP 0. Add the latch and U82 (≈ 50 ns): data reaches the host about 470 ns after the strobe starts.
- **Exactly one slot per access** in every case.

**Limits and assumptions.**
- **Strobe timing:** the strobes are assumed to stay low for the whole host access, with address and write data stable while they are low. The incomplete Interface0 sheet implies this but does not yet guarantee it. If the strobe starts at E rise, there is about 90 ns to spare before E falls at 0.89 MHz.
- **Fast mode:** the 1.78 MHz fast mode (E high 280 ns) cannot be served.
- **Connector pins:** `NextFree` and `DevSel0` reach this board as global labels. On a split-board build they need connector pins; J59-1 and J59-8 are free.

**Checks.**
- **Netlist:** every new and rewired pin is on the stated net. U177.6 → U173.12 is wired directly.
- **ERC:** 22 errors, unchanged and all pre-existing. 324 items in total, the same as after F18.
- **Render:** both sheets checked.

### 12.9 Applied: F21, registered palette select (2026-12-12)

Backup of every sheet and the project file: `.konnect/rollback/pre-F21-20261212-171526/`. Only `PaletteMux.kicad_sch` (PaletteMultiplexer) changed.

**Register.** U179 (74HCT377, new) registers the palette select and the output-source select together.

| Pin(s) | Net |
|---|---|
| D0–D3 | `SelPalette0..3` (U158 outputs and R23–R26 pull-downs, unchanged) |
| D4–D6 | `VSource0..2` (from J115, unchanged; U42 still decodes the raw code for the U158 enables) |
| D7 / Q7 | GND / no-connect |
| Q0–Q3 | `SelPaletteR0..3` → U62/U63 A0–A2 and E2/E3 (were `SelPalette0..3`) |
| Q4–Q6 | `VSourceR0..2` → U159/U160/U161 S0–S2 (were `VSource0..2`) |
| CP | `14M` |
| `~E` | `~{PalLoad}` = NOR(`PixelClock`, `~{HCountEnable}`), U180A (74ACT02, new; B–D spare, inputs to GND) |

**Why it is clock-enabled.** The index path takes about 108 ns: U30 → U33–U39 (151) → U40/U41 (153) → U158. That is more than one 70 ns clock. A register loading on every clock would capture a half-settled value on the first clock of each 2-clock pixel at CPP 0.
- **Inside the count window:** `~{PalLoad}` is low only on `PixelClock` edges. These are the edges where U31 and U30 move to the next pixel, so the register captures each pixel at the end of its own period, 2^(CPP+1) clocks (≥ 140 ns) after it started to change.
- **Outside the window:** `PixelClock` stops, and `~{HCountEnable}` high keeps the register loading every clock. So the border, sync and blank still update.

**Effect.**
- **Clean code changes:** all four palette bits and all three source bits now change on the same edge. The 238s no longer decode intermediate codes, and the 4051s no longer pass through intermediate channels (the glitch in F21).
- **Latency:** the palette image now comes out one pixel later. The window edges are quantised to pixel edges and stay lined up with the pixels, because the source select goes through the same register.
- **Select levels:** `VSource` now reaches the HC4051 selects through an HCT output. Before, an LS148 drove them directly, which is below the HC input high level.

**Switches.** U43–U58 changed from CD4066B to 74HC4066: same pinout, same supply pins (14/7), and the HCT238 outputs drive them. At 5 V the 74HC4066 switches in about 15–25 ns, against 70–140 ns for the CD4066B, and its on-resistance is about 50 Ω instead of a few hundred. So the overlap where two palette levels are tied together shrinks in proportion.

**Timing at CPP 0 (pixel = 140 ns).**
- **Select path:** 377 CP→Q ≈ 30 + 238 ≈ 30 + HC4066 enable ≈ 25 ≈ 85 ns, within the 140 ns pixel. Before this fix it was about 140 ns typical and 280 ns worst.
- **Enable path:** U26 CP→Q ≈ 20 + U27 (F253) ≈ 9 + U180 ≈ 8 + 377 `~E` set-up ≈ 25 ≈ 62 ns, against 70.
- **Data:** the register samples at least 140 ns after the index starts to change, against about 108 ns needed.
- **Result:** palette modes work at CPP 0, and no CPP restriction is needed.

**8 bpp.**
- **Inside the window:** the DAC path (U155, every clock) is unchanged. `VSourceR` is 5 (ISource) throughout the window.
- **Window start:** the DAC switches on one clock before `VSourceR` reaches 5. That clock still selects channel 7, which is also `ISource`, so nothing visible changes.

**Limits.**
- **Right edge of the window:** when the window closes, U158 changes from the bitmap half to the border half about 85–100 ns after the edge. The register loads every clock from then on, so the first clock after the window can show one stray palette for 70 ns before the border colour settles. The same thing happened before this change. Fixing it would mean taking the U158 enables from the registered `VSourceR`, which changes the U158 timing.
- **Connector pin:** `PixelClock` reaches this sheet as a global label. On a split-board build it needs a connector pin (J114 and J115 are full; J16 pin 8 carries `14M`).
- **Output levels:** if any palette level relied on the CD4066 on-resistance, check the RGB output levels after the switch change.

**Checks.**
- **Netlist:** U179 and U180 are on the nets above. U62/U63 take only `SelPaletteR*` and U159–U161 only `VSourceR*`. U158, R23–R26 and U42 stay on the raw nets.
- **ERC:** 22 errors, unchanged and all pre-existing. 324 items in total, the same as after F19.
- **Render:** checked. The §10 note on the sheet was moved 12.7 mm left to clear U179's labels.

### 12.10 Applied: F22, page register bits (2026-12-12)

Backup of every sheet and the project file: `.konnect/rollback/pre-F22-20261212-172127/`. Changed sheets: `controlRegisters.kicad_sch` (ControlRegisters) and `RegisterIO.kicad_sch` (RegisterInterface).

**Cause.** The register latches (U84/U85 and the others, U67, U93/U94/U98/U135) are drawn on ControlRegisters as the plug-in module and are `on_board no`. On the main board, the Reg0 bits arrive at J63 on RegisterInterface. Both sheets used local labels, so J63 and the on-board page logic (U76C/D, U90, U25A/B) were on separate nets. The LS inputs floated high: `PageSize` = 11 and `Page13` = `Page14` = 1.

**Page bits.** The 18 local labels `PageSize0/1` and `PagedA13/14` are now global labels: 14 on ControlRegisters and 4 at J63.

| Net | Pins |
|---|---|
| `PageSize0` | J63.1, U76.5, U90.4 |
| `PageSize1` | J63.2, U76.9, U90.12 |
| `PagedA13` | J63.3, U90.5 |
| `PagedA14` | J63.4, U90.13 |

So `Page13` = (`~PageSize0`·A13) + (`PageSize0`·`PagedA13`), and `Page14` likewise, as the sheet's page-size note specifies. The shapes are input at U76/U90, output at the module's U84 and passive at the connectors.

**Register-5 strobes.**
- **Module gates:** `~{SelectRegister5}`, `~{ClkExtRead}` and `~{ClkExtWrite}` reached the board through U25C/D. These gates belong to the module drawing, but they had borrowed the on-board U25, so U25 pins 9, 10, 12 and 13 had no driver on the board. Those two gates are now U181C/D (74LS32, `on_board no`, like U93/U94/U98/U135). U181A/B are spare with inputs to GND, and U181E is powered.
- **On-board spares:** U25C/D are spare: inputs to GND, outputs unconnected.

**Limits.**
- **No module fitted (added after the fix):** R30–R33 (10k to GND, on ControlRegisters) pull `PageSize0/1` and `PagedA13/14` low. With no Reg0 module the page size defaults to 00 (8 KB, pass-through), not the invalid 11. A 10k resistor cannot hold an LS input low (0.4 mA × 10k ≈ 4 V), so U76 changed from 74LS04 to 74HCT04 and U90 from 74LS08 to 74HCT08. HCT inputs accept the TTL levels of the module's LS374, and their outputs drive the same LS loads (U25, U83D). The spare U76B/E/F inputs, which had no-connect flags, now go to GND, because CMOS inputs must not float.
- **Strobes to the modules:** `~{RegBank0..7}` (U91) and `~{ClkExtRead}`/`~{ClkExtWrite}` (U98A/B, off-board) still connect to nothing on the main board. J63–J70 carry only the eight data bits of each register, so the strobes have no path to the modules. That concerns the module interface, not F22.

**Checks.**
- **Netlist:** the nets above are as listed. U25 pins 9, 10, 12 and 13 are on GND. U181 is off-board and not in the netlist.
- **ERC:** 22 errors, unchanged and all pre-existing. 320 items in total, down from 324: four `isolated_pin_label` warnings are gone. The pull-downs added nothing.
- **Pull-downs:** R30–R33 pin 1 are on `PageSize0`, `PageSize1`, `PagedA13` and `PagedA14`, and pin 2 is on GND. U76 pins 3, 11 and 13 are on GND.
- **Render:** checked. The red F22 note is below the module gate grid.

### 12.11 Applied: F23, font ROM timing in text mode (2026-12-14)

Backup of every sheet and the project file: `.konnect/rollback/pre-F23-20261214-150646/`. Changed sheets: `viewport.kicad_sch` (ViewPort), `BitmapPixelCounter.kicad_sch`, `alpha.kicad_sch` (AlphaGenerator) and `bitmapMemory.kicad_sch` (label type only). The fitted font ROM is a 120 ns part.

**Second fault, found while fixing F23 (F19 interaction).** In text mode a host slot inside the window puts the host's byte on `BD` for one clock. `BD` addresses the font ROM directly, so the ROM output is disturbed and needs a full access time to recover. A slot that ends within the ROM access time before a U30 load edge gives a wrong glyph row: text-mode snow. The F19 model checked only the direct RAM → U30 path, which is correct in graphics modes.

**Fix.**

| Sheet | Part / pin | Change |
|---|---|---|
| AlphaGenerator | U182 74F377 (new), C98 100nF | Font address latch. D = `BD0`–`BD7`, Q = `FD0`–`FD7` → U138 A3–A10 (same bit mapping as before). CP = `14M`, `~E` = `HSlot`: it loads on every edge except the one that ends a host slot, so host data never reaches the ROM address |
| BitmapMemory | `HSlot` labels | Local → global (output at U173.10), so AlphaGenerator can use it |
| ViewPort | U113 pin 1 | X2 → +5V. The fetch decode is X5·¬X7·¬X8·¬X9, so `~{BitmapRead}` goes low at X = 33 instead of X = 37 |
| ViewPort | U114D (was spare), U154 D3/Q3 (was GND / unconnected) | `~{FetchLateD}` = NAND(`FetchSR`, X2), with `FetchSR` the active-high fetch latch (U114 pin 6). U154 registers it on `14M`: global `~{FetchLate}` goes low at X = 37, where `~{BitmapRead}` used to |
| BitmapPixelCounter | U172A pin 2 | `~{BitmapRead}` → `~{FetchLate}`. `FetchPre` = NOR(`~{FetchLate}`, `LoadEnable`). The later X2 pulses of `~{FetchLate}` fall inside the load window and are masked by `LoadEnable` |

**Why the review's suggested fix alone was not enough.** Opening the window 4 clocks earlier with `~{BitmapRead}` still feeding U172A would also block host slots for those 4 clocks. The F19 worst-case latency would grow from 6 to about 10 clocks (≈ 750 ns), past the ≈ 560 ns of E high. `~{FetchLate}` keeps `FetchPre` exactly as it was, so host latency and the cycle model of §12.8 are unchanged.

**Timing (worst case, data sheet maximums).**
- **`~{FetchLate}` path:** X2 27 + LS00 15 + LS175 setup 20 ≈ 62 ns, against 70.
- **Window open to `BD` valid:** LS175 30 + F32 6 + LS08 20 (RAM `~OE`) + RAM 6 + F245 7 ≈ 69 ns. U182 may miss `BD` at the first edge (X = 34) and take it at the next (X = 35).
- **Latch to U30:** F377 9 + ROM 120 + LS157 27 + LS377 setup 20 ≈ 176 ns.
- **First character:** U30's protected pre-window load is at the end of X = 38. From the latch edge that is 280–350 ns, giving 104–174 ns of margin. The worst case is a host slot in X = 34 after a missed first edge: the latch then takes character 0 at the start of X = 36, leaving 210 ns, still 34 ns of margin. A 200 ns ROM would fail that rare case; 150 ns or faster is needed.
- **Later characters:** the latch follows the address counter one clock later, and a host slot delays it by at most one more clock. That leaves at least 14 clocks of the 16-clock text byte period.
- **After a slot:** the latch skips the edge that ends the slot and then reloads. The display address returns in ≈ 44 ns (§12.8 path with F377 setup), so the reload is always valid. Because the display address does not change across a slot, `FD` normally does not change at all.

**Side effects.**
- `~{BitmapRead}` (also `~{HFetchEnable}` at J7-5) is now low from X = 33. In graphics modes the extra clocks are only BLANKLD loads of blank data, as before.
- **Split-board build:** `HSlot` and `14M` reach AlphaGenerator as global labels. J107-7 is free for `HSlot`; `14M` needs a connector pin.
- U114D was spare, drawn off the A4 page with no-connect flags on all three pins. It is now used and moved onto the page. U114C and U115D are still spare and still off the page.

**Checks.**
- **Netlist:** U113.1 on +5V. U114.12 and U114.6 on `/ViewPort/FetchSR`, U114.13 on X2, U114.11 and U154.13 on `~{FetchLateD}`. U154.15 and U172.2 on `~{FetchLate}`, U154.10 still on `~{BitmapRead}`. U182 D0–D7 on `BD0`–`BD7`, Q0–Q7 on `FD0`–`FD7`, pin 1 `HSlot`, pin 11 `14M`. U138 A3–A10 on `FD0`–`FD7`.
- **ERC:** 26 errors, the same as the committed state (HEAD) and all pre-existing. One new warning: `lib_symbol_mismatch` on C98, which every other `C_Small` on the project already has.
- **Render:** ViewPort and AlphaGenerator checked.

### 12.12 Applied: F24, 200-line PAL window (2026-12-14)

Backup of every sheet and the project file: `.konnect/rollback/pre-F24-20261214-153345/`. Changed sheet: `viewport.kicad_sch` (ViewPort).

**Change.** U16A (74LS20, `PALVEnd`) pins 1 and 2 were Y1 and Y3. They now go to +5V through a short stub, in the same style as the other unused gate inputs on the sheet. The decode is Y4·Y8, so `PALVEnd` first goes low at line 272 instead of 282. `PALVStart` (U16B, Y3·Y6·¬Y7·¬Y8 = 72) is unchanged.

**Result.**
- **Window:** PAL lines 72–271 = 200 lines, the same height as NTSC (47–246). At 8 bpp / CPP 0 that is 32,000 bytes, which fits the 32 KB RAM, so no rows wrap.
- **Rows:** 200 is a multiple of 1, 2, 4 and 8, so the last row is no longer partial at any row-repeat setting (§12.7).
- **Position:** the centre is now line 172, close to the centre of the PAL visible field (about 23–310, centre 166). It is no longer 5 lines low.

**Partial decode check.** Y4·Y8 is also true at lines 273–287 and 304–311. Those only reset an already reset latch. The set decode (Y3·Y6·¬Y7·¬Y8) is true only within lines 64–127, so set and reset never overlap.

**Not changed.** The decodes are still unregistered partial decodes feeding the U11C/D latch (the F25 pattern). The window edge still reaches the display through U115/U154, which registers it on `14M`.

**Checks.**
- **Netlist:** U16 pins 1 and 2 are on +5V, pin 4 is on Y4, pin 5 on Y8, pin 6 on `PALVEnd`.
- **ERC:** 248 items, 20 errors, all pre-existing; the edit added none. Between F23 and F24 the other sheets were re-saved in KiCad, which removed 81 older items (mostly `lib_symbol_mismatch`), so this count is lower than in §12.11.
- **Render:** checked.

### 12.13 Applied: F25, registered sync and blank latch inputs (2026-12-14)

Backup of every sheet and the project file: `.konnect/rollback/pre-F25-20261214-155250/`. Changed sheet: `FrameTiming.kicad_sch`.

**Wiring fault found first.** U59A pin 1, the reset input of the HSync latch, carried the global label `~{ResetY}`. The sheet note (since commit 0c7c0c1) says HSync ends at the horizontal reset, and the matching HBlank latch (U66A pin 1) uses `~{ResetX}`. As drawn, HSync was set at X = 820 on the first line and then stayed on until the next Y reset, so it was asserted for almost the whole frame. U59A pin 1 now takes the registered X reset (below).

**Why the inputs are registered, not the outputs.** §12.2 suggested registering `~{HSync}`, `~{VSync}` and `~{Blank}`. That only cleans the outputs: a decode glitch on a set or reset input would still latch and stay latched until the opposite input fires. So the latch inputs are registered instead. They are then stable for the whole clock, and the latch outputs change once, a fixed delay after the `14M` edge.

**Change.** New U183 74F175, CP = `14M`, `~MR` = +5V. U59A/B and U66A/B and their wiring moved 15.24 mm right to make room for the labels.

| U183 | D (raw) | Q (registered) | Feeds |
|---|---|---|---|
| FF0 | `~{HSet}` = U129 pin 8 (X = 820 decode) | `~{HSetR}` | U59B pin 5 (HSync set) |
| FF1 | `~{HBSet}` = U65B pin 8 (X = 804 decode) | `~{HBSetR}` | U66B pin 5 (HBlank set) |
| FF2 | `~{ResetX}` | `~{ResetXR}` | U59A pin 1 (HSync reset, was `~{ResetY}`) and U66A pin 1 (HBlank reset) |
| FF3 | `~{ResetY}` | `~{ResetYR}` | U59D pin 13 (VSync set) and U66D pin 13 (VBlank set) |

The VSync and VBlank resets (`~Y2`, `~Y5` through U127B/F) are single counter bits, which cannot glitch, so they stay as they are. `~{ResetX}`/`~{ResetY}` keep their other loads (the position counters and the connectors) unchanged. C99 100nF decouples U183.

**Timing (worst case).**
- **D setup paths:** `~{HSet}`: X CP→Q 27 + LS04 15 + LS30 20 + F175 setup 3 ≈ 65 ns, against 70. This is why U183 is an F part; an LS175 (20 ns setup) would miss. `~{HBSet}` ≈ 45 ns. `~{ResetX}` ≈ 42 ns (U10 is ALS).
- **`~{ResetY}`:** about 80 ns worst case (Y CP→Q + the U9/U110 decode), about 45 ns typical. Y only changes at the line wrap and `~{ResetY}` is low for the whole last line, so a late decode only affects the first clock of a line. If that ever proves marginal, registering `~{ClrY}` (the last clock of the last line, already settled for a whole line) is the safe alternative; it would start VSync one line later.
- **Outputs:** F175 CP→Q 10 + two LS00 30 ≈ 40 ns after the edge. U78–U81 (`~{HSync}` on `~PE`, `~{VSync}` on `~MR`, both synchronous) need 20 ns setup, so ≈ 60 ns against 70.

**Effect on the frame.** Every set and reset is one clock later than its decode, so the widths do not change:
- HSync X 821–916 and X 0 of the next line (97 clocks, 6.8 µs). HBlank X 805 to X 0 (113 clocks).
- VSync and VBlank start on the second clock of the last line and end as before (`~Y2` / `~Y5`).
- The HSync width is an F27 question. The top-left sheet note still gives the old half-count values (410/437); the text box beside it is current.

**Checks.**
- **Netlist:** U183 pins 4/5/12/13 on `~{HSet}`, `~{HBSet}`, `~{ResetX}`, `~{ResetY}`; pins 2/7/10/15 on `~{HSetR}`, `~{HBSetR}`, `~{ResetXR}`, `~{ResetYR}`; pin 9 `14M`, pin 1 +5V. U59 pins 1/5/13 and U66 pins 1/5/13 on the registered nets. U129 pin 8 and U65 pin 8 drive only U183.
- **ERC:** 248 items, 20 errors, unchanged; the edit added none.
- **Render:** checked. A first placement put U183 D0 on the `VSource2` wire; it was moved clear before the checks above.

### 12.14 F26: already fixed in commit fd052d1 (checked 2026-12-14)

No schematic change. Commit fd052d1 ("prevent floating ram page register", 2026-12-12) renamed the labels on U122 Q0/Q1 from `C0`/`C1` to `C4`/`C5`, which is the fix proposed in §12.2.

**Checks.**
- **Sheet:** U121 Q0–Q3 carry `C0`–`C3` and TC carries `CC`, which clocks U122. U122 Q0/Q1 carry `C4`/`C5`; Q2, Q3 and TC have no-connect flags.
- **ERC:** the two `pin_to_pin` errors between U121 and U122 pins 13 and 14 are gone.

**Correction to §12.2 (netlist gap).** The DragonInterface parts are not missing through a broken symbol instance. Their instance paths match the sheet (`/6c4ef05c…/f34f9fb0…`, page 13). Every part on the sheet (IC26, PL7, NT49, U107–U109, U116, U117, U120–U126) is marked `on_board no`, so kicad-cli leaves them out of the netlist on purpose. The sheet is drawn as the plug-in host module, like the register module on ControlRegisters (§12.10).

**Still open on this sheet (design intent needed, not changed).**
- **IC26 CA1 (`~{VP}`) and CB2 (`~{RP}`):** these labels exist only on this sheet and have no driver.
- **`~{BitmapRead}`:** U108E/U120A still gate `ActiveAddress` with it. Since F23 it opens at X = 33 instead of X = 37. That affects only this module's address/data latches, not the main board.

The two IC26 `pin_not_driven` errors stay until those are decided.

**Follow-up (2026-12-14): U121/U122 `~MR` tied high.** The undriven local label `~{MR}` on U121 pin 1 and U122 pin 1 was replaced by +5V power symbols on each pin, so the counter now runs freely. Backup: `.konnect/rollback/pre-F26mr-20261214-162855/`. The counter outputs `C0`–`C5` and `CC` are still unused. It looks like the "safe iDMA window" counter that the sheet's text box describes as still to be proved; the F19 arbiter on BitmapMemory now does that job. U122 is clocked from U121 TC (`CC`), the ripple pattern F15 removed from the position counters. That is worth changing (CP = `14M`, CEP/CET = `CC`) if the counter is ever used. ERC: the U121 `pin_not_driven` error is gone (247 items, 19 errors), and nothing was added. Render checked.

### 12.15 Applied: F27, sync widths and picture centring (2026-12-14)

Backup of every sheet and the project file: `.konnect/rollback/pre-F27-20261214-165947/`. Changed sheet: `FrameTiming.kicad_sch`.

**Decisions.** Move the blanking so the picture is centred (the viewport window stays at X 40–360). Keep 917 clocks a line for both NTSC and PAL. Make VSync 3 lines.

**Horizontal.** HSync and HBlank no longer end at the X wrap. Each latch now has its own end decode, so `~{ResetX}` is no longer used on this sheet.

| Signal | Set decode | Reset decode | Active (after the U183 register) | Width |
|---|---|---|---|---|
| HBlank | U65B: X6·~X7·~X8·X9 (first true at 576) | U184B 74LS20: X9·X7·X6·X5 (736) | X 577–736 | 160 clocks, 11.17 µs |
| HSync | U129A 74LS30: X2·X4·X6·~X7·~X8·X9 (596) | U184A 74LS20: X9·X7·X4·X3 (664) | X 597–664 | 68 clocks, 4.75 µs |

- **Porches:** front 20 clocks (1.40 µs), back 72 clocks (5.03 µs).
- **Centring:** the active line is X 737–576 through the wrap, 757 clocks, centred at X ≈ 199. The window centre is X 200.
- **Decode glitches:** these are partial decodes. A simulation over 0–916 shows each is first true at the value above. The set and reset decodes never overlap. Any later repeats fall while the latch is already in that state. U183 registers all four inputs, so glitches cannot reach the latches (§12.13).
- **Inverters:** U127B and U127F, which used to give `~Y2`/`~Y5`, now give `~{X7}` and `~{X8}` for U65B. U127A/D still give the inverted X7/X8 for U129A.

**Register.** U183 is now a 74F174 (six flip-flops; was 74F175), CP = `14M`, `~Mr` = +5V.

| D | Q | Feeds |
|---|---|---|
| `~{HSet}` | `~{HSetR}` | U59B pin 5 (HSync set) |
| `~{HSEnd}` | `~{HSEndR}` | U59A pin 1 (HSync reset) |
| `~{HBSet}` | `~{HBSetR}` | U66B pin 5 (HBlank set) |
| `~{HBEnd}` | `~{HBEndR}` | U66A pin 1 (HBlank reset) |
| `~{ResetY}` | `~{ResetYR}` | VSync/VBlank set, and the reset gates below |
| D5 tied to D4 | Q5 no-connect | spare |

Worst-case D setup: `~{HSet}` ≈ 65 ns (unchanged), `~{HBSet}` ≈ 60 ns (LS04 + LS20), `~{HSEnd}`/`~{HBEnd}` ≈ 45 ns. All are within the 70 ns clock.

**Vertical.**
- **VSync:** now reset by Y1 (it was `~Y2`). It is active on the last line and lines 0 and 1, which is 3 lines.
- **VBlank:** still reset by Y5, 33 lines (the last line and lines 0–31).
- **Race fixed.** On the last line (PAL 311; NTSC 261, which has Y2 set), the old `~Y2`/`~Y5` reset inputs were already active while `~{ResetYR}` held the set input active. Both NAND inputs were low and the latch output was undefined when the set was released. The resets are now gated with new U186 74LS00:
  - U186A = NAND(`~{ResetYR}`, Y1) → U59C pin 9.
  - U186B = NAND(`~{ResetYR}`, Y5) → U66C pin 9.
  - This means a reset cannot be active while the set is.
- **Simulation:** checked for NTSC (262 lines) and PAL (312 lines), with no set/reset conflict.
- **Output path:** the vertical outputs go one LS00 through U186 and two through the latch after Y changes. This is the same depth as the old U127 inverter path.

**F17/F18 ordering restored.** The row logic on AddressReguster assumes HSync ends before the X wrap, while Y still shows the current line (U102 clocked at the end of HSync, `~VHold` from `~VCountEnable`). Commit 0c7c0c1 and F25 had moved the end of HSync to the wrap or later. It now ends at X 664.

**Side effect (cosmetic).** The vertical sync and blank edges follow Y, which changes at the X wrap. The wrap is now in the active line, to the right of the picture window. The first and last blanked lines therefore start or stop part-way along a line, in the right border. TVs ignore this.

**Not changed.**
- **NTSC line length:** stays at 917 clocks (nominal is 910). The line rate is 15.61 kHz, 0.8 % fast, which is within TV lock range.
- **Top-left sheet note and text box:** updated afterwards (same day, backup `.konnect/rollback/pre-F27notes-20261214-190144/`) to the new values, in X counter positions instead of the old half counts.

**New parts.** U184 74LS20 (unit C power), U186 74LS00 (C/D are spares with their inputs tied to GND and their outputs no-connect; unit E is power), and C100/C101 100nF decoupling for them.

**Checks.**
- **Netlist:** U183 pins 3/4/6/11/13 carry `~{HSet}`/`~{HSEnd}`/`~{HBSet}`/`~{HBEnd}`/`~{ResetY}`, pin 14 is tied to 13, pins 2/5/7/10/12 carry the R nets, and pin 15 is unconnected.
  - U184: pins 1/2/4/5 X9/X7/X4/X3, pins 9/10/12/13 X9/X7/X6/X5.
  - U186: pins 3 and 6 go to U59 pin 9 and U66 pin 9.
  - U65B: X6, `~{X7}`, `~{X8}`, X9.
  - U129A: X2, X4, X6, X9, X9, and the U127A/D outputs.
  - U59 pins 1/13 and U66 pin 1 are on `~{HSEndR}`, `~{ResetYR}` and `~{HBEndR}`.
- **ERC:** 247 items, 19 errors, unchanged; the edit added none.
  - A first run reported extra errors. The rewritten sheet note had raw line breaks inside its string, and kicad-cli then silently skipped every item after it in the file, although the netlist export still read them. The note now uses `\n`.
- **Render:** checked. U127B/F were moved under J44 to clear U129A, and U186C/D and the U184C/U186E labels were moved clear of the text box and U69A.

### 12.16 Applied: F28, `~{Border}` polarity (2026-12-14)

Backup of every sheet and the project file: `.konnect/rollback/pre-F28-20261214-192712/`. Changed sheet: `FrameTiming.kicad_sch`.

**Fault.** U69A (74LS30) is the NAND of the seven active-low source selects (`~{External}`, `~{Blank}`, `~{Sprite}`, `~{HCountEnable}`, `~{Tile}`, `~{VSync}`, `~{HSync}`). Its output is low only when all of them are high, which means no other source is active. That is already `~{Border}`. U127C then inverted it again, so `~{Border}` was low whenever any other source was active.

**Change.** U69A pin 8 now drives the `~{Border}` global label directly. U127C is moved to the spare row at the bottom of the sheet, with its input on GND and its output no-connect.

**Effect.**
- **U68 (74LS148):** no change in output. With `~EI` low, the encoder gives the same code (the Border code) for "only I0 active" and "no input active". That is why the fault was harmless here. U68 GS and EO are unused.
- **J15 pin 1 (ViewportOutput) and J98 pin 1 (RegisterIO):** these now see the correct polarity, low only during border. Anything off-board that used the old polarity must be inverted.
- **Timing:** one LS04 less in the path, so `~{Border}` arrives about 15 ns earlier.

**Checks.**
- **Netlist:** the `~{Border}` net is U69 pin 8, U68 pin 10, J15 pin 1 and J98 pin 1. U127 pin 5 is on GND and pin 6 is unconnected.
- **ERC:** 247 items, unchanged; the edit added none.
- **Render:** checked.
