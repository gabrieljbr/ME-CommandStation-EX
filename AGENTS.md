# Layout & Hardware Context (`CommandStation-EX`)

This file documents the custom model railroad layout configuration, I2C/PCA9685 wiring, diagnostic commands, and ongoing hardware troubleshooting findings for this repository.

## Hardware & I2C Topology

- **Controller:** Arduino Mega 2560 running DCC-EX, connected to JMRI (PanelPro).
- **PWM Hubs:** 4× PCA9685 16-channel boards arranged in a physical daisy chain of `0x40 -> 0x41 -> 0x43 -> 0x42` (~1 m between boards, ~4 m total; Arduino located near the center).
- **VPIN & Address Mapping** (full pinout in [pca9685_pinout.md](pca9685_pinout.md)):
  - `0x40` → VPIN `100–115` (created by default in `IODevice.cpp`) — Left Main / `CP_101` (ID `101`)
  - `0x41` → VPIN `116–131` (created by default in `IODevice.cpp`) — Crossover West / `CP_103`, `CP_104`, `CP_105`
  - `0x43` → VPIN `132–147` (configured in `myHal.cpp`) — Crossover East & Yard / `CP_106` (ID `106`), `YARD_EXIT` (ID `107`)
  - `0x42` → VPIN `148–163` (configured in `myHal.cpp`) — Right Main / `CP_102` (ID `102`)
- **I2C Clock:** Forced to `10000` Hz in `myHal.cpp` (`I2CManager.forceClock(10000);`) — lowered from `50000` Hz to maximize rise-time margin over the 4 m Ethernet run.

## Dual-Bus Wiring Architecture

To prevent DCC track EMI and servo/LED current spikes from corrupting I2C:

1. **Dedicated 5V Power Bus (`V+` / `GND`):** Separate heavy-gauge 5V power supply wired directly to each PCA9685 board's 2-pin screw terminal for servos and LEDs.
2. **Cat 5/6 Ethernet Inter-Board Bus (Logic & I2C only):** Carries `SDA`, `SCL`, `VCC` (clean 5V from Arduino), and `GND` using twisted-pair shielding:
   - **Pair 1 (Blue / Blue-White):** `SDA` + `GND`
   - **Pair 2 (Green / Green-White):** `SCL` + `GND`
   - **Pair 3 (Orange / Orange-White):** `VCC` (combined)
   - **Pair 4 (Brown / Brown-White):** `GND` (combined)
   - Never run `SDA` and `SCL` on the same twisted pair.

## Useful DCC-EX Diagnostic Commands

- `<D HAL SHOW>` — Scans the I2C bus and lists all configured HAL devices and whether any are `OFFLINE`.
- `<D HAL RESET>` — Re-initializes all HAL devices (recovers software `OFFLINE` state; note that a full power cycle is required if a PCA9685 chip's internal I2C state machine is wedged).
- `<D SERVO <vpin> <pos>>` — Moves a servo VPIN directly for live endpoint testing without reflashing.
- **Auto-recovery in `IO_PCA9685.cpp`:** On a runtime I2C failure (timeout/NAK), a PCA9685 now transitions to `DEVSTATE_PROBING` (`RECOVERING`) and retries re-initialization every 1 s (up to 5 attempts), re-applying held outputs (signal LEDs) and resuming interrupted servo animations once back online. If all 5 attempts fail (or the board was absent at boot), it falls back to `DEVSTATE_FAILED` (`OFFLINE`) until `<D HAL RESET>` or reboot.

## Troubleshooting Log — I2C Timeouts After Ethernet Rewiring (2026-12-25)

### Initial Symptom
After upgrading from unshielded flat cable to Ethernet I2C cabling and separating the 5V `V+` power bus, `0x43` (`106`, `107`) stopped responding while `0x40` (`101`) and `0x41` (`105`) worked.

### Isolation Tests & Findings
1. **`<D HAL SHOW>`:** All 4 boards (`0x40`, `0x41`, `0x42`, `0x43`) answered on the I2C scan, confirming physical continuity, while `0x43` was latched `OFFLINE`.
2. **`<D HAL RESET>` + first interaction (DCC track power OFF):** `0x43` came back online, then immediately threw `PCA9685 I2C:0x43 failed I2C bus timeout` on the first `[T 105 1]` → `[H 106 1]` move. Because DCC track power was **off**, DCC track EMI was ruled out as the primary trigger.
3. **Unplugging servo `106` + full power cycle:** All 4 boards ran 30+ consecutive turnout throws (including rapid-firing `107`, `102`, `103`+`104`, `105`) with zero errors. Reconnecting servo `106` and throwing `[T 106 0]` immediately caused `PCA9685 I2C:0x42 failed No response from device (address NAK)`.
4. **Disconnecting `0x42` (and the `0x43 -> 0x42` cable):** With `40 -> 41 -> 43` only and servos `106` & `107` connected, many consecutive throws ran with zero errors.
5. **Connecting `0x42` directly into `0x43` (bypassing the long `0x43 -> 0x42` cable, no peripherals on `0x42`):** Running a locomotive (**DCC track power ON**) and throwing every turnout (`101`–`107`, with `106` and `107` connected on `0x43`) produced **zero timeouts**.

### Conclusions
- The Ethernet cabling from `40 -> 41 -> 43`, board `0x43`, servos `106`/`107`, and board `0x42` itself are all healthy — even with a locomotive running and DCC track power on.
- The fault is isolated to either:
  1. The **long `0x43 -> 0x42` Ethernet cable** (wiring/crimp/twisted-pair issue, or the extra length pushing total bus capacitance over the limit at 50 kHz), or
  2. One of **`0x42`'s peripherals** (servo `102` or its signals).

### Changes Applied
- Added `DELAY(500)` between paired crossover turnouts (`CP_103`/`CP_104` and `CP_105`/`CP_106`) in [myAutomation.h](myAutomation.h) to stagger servo startup inrush current.
- Lowered `I2CManager.forceClock(...)` from `50000` Hz to `10000` Hz (and ensured `0x42`/`0x43` are uncommented) in [myHal.cpp](myHal.cpp).

### Follow-Up Tests (2026-12-26 – 2026-12-27)
6. **Remade `0x43 -> 0x42` Ethernet cable (at 50 kHz):**
   - Cable connected to `0x43` + locomotive running (DCC track power ON) → **zero errors**.
   - Board `0x42` added + locomotive running (DCC track power ON) → **zero errors**.
   - Turnout `102` added (track power OFF) → normal throws passed, but rapid-firing `107` 3 times in ~3 s caused `PCA9685 I2C:0x43 failed I2C bus timeout`.
7. **Lowered I2C clock to `10000` Hz (`myHal.cpp`):**
   - Held up with `102` connected during initial tests.
   - After reconnecting **all `0x42` signal peripherals** and turning **DCC track power ON** (with locomotive running), `PCA9685 I2C:0x43 failed I2C bus timeout` (and `0x40` in an earlier run) occurred again even at 10 kHz.
8. **Updated Conclusion:** Remaking the `0x43 -> 0x42` cable and dropping to 10 kHz improved stability margin, but **passive single-ended I2C over 4 m with all 4 boards, all signal leads, and DCC track power ON** is past its physical noise/capacitance limit.

## Hardware Upgrade Options Evaluated (2026-12-27)

All three active options support future **block occupancy detectors** and a future **JMRI Panel** (JMRI already mirrors DCC-EX turnouts, signals, and I2C sensors natively over USB):

1. **TCA9548A / PCA9548A I2C Multiplexer (Cheapest local test — 1 board total):**
   - `PCA9548A` (2.3–5.5 V) and `TCA9548A` (1.65–5.5 V) are pin- and software-identical at 5 V on the Mega.
   - Mounted at the center Mega with 8 isolated sub-buses (`SD0/SC0`–`SD7/SC7`): e.g. `SubBus_0` → `0x41 -> 0x40` (~2 m) and `SubBus_1` → `0x43 -> 0x42` (~2 m), or 1 dedicated channel per board, leaving 4–6 channels free for future `MCP23017`/`PCF8574` occupancy detectors.
   - **Natively supported by DCC-EX** (`{I2CMux_0, SubBus_x, addr}` in `myHal.cpp`); keeps 100% of existing EX-RAIL code.
   - Widely available locally in Brazil (Mercado Livre ~R$ 18–25).
   - *Caveat:* Each sub-bus is still passive single-ended I2C (cuts capacitance in half, but less EMI-immune than differential).

2. **PCA9615 Differential I2C (Best EMI immunity while keeping EX-RAIL):**
   - Pure hardware I2C-to-differential-I2C transceiver — **no extra Arduinos** (1 at Mega + 1 per PCA9685 with a short 5–10 cm local I2C jumper).
   - Uses Cat 5/6 twisted pairs with differential noise cancellation (up to ~30 m): `DSDA+`/`DSDA-` on one twisted pair, `DSCL+`/`DSCL-` on a second pair.
   - Works without an RJ45 crimping tool via either pre-made 1–1.5 m Ethernet patch cables or soldering headers/screw terminals to the 0.1" differential breakout pads. Check 3.3 V vs 5 V power jumpers on QwiicBus-style boards.
   - Zero DCC-EX code changes; future `MCP23017`/`PCF8574` occupancy boards plug into each node's local I2C jumper.
   - *Availability:* Rarely in local Brazilian stock (Amazon BR / Mercado Livre); requires importing via AliExpress / Shopee Internacional.

3. **RS-485 C/MRI with JMRI (Classic distributed bus, local parts):**
   - Requires a **USB-to-RS485 adapter** on the JMRI Raspberry Pi plus a **MAX485 + Arduino Nano** at each remote node (`MAX485` speaks Serial/UART, not I2C, so it cannot connect directly to a PCA9685).
   - Differential RS-485 is virtually immune to DCC EMI over long runs and excels at occupancy detection; all parts (`MAX485`, Nanos) are readily available in Brazil.
   - *Trade-off:* C/MRI talks to JMRI rather than DCC-EX, so turnout/signal/interlocking logic in `myAutomation.h` / `signalDefinitions.h` would need to be migrated into JMRI (Signal Masts / LogixNG).

4. **P82B715:** Single-ended bus buffer; largely obsolete/discontinued — skipped.

### Next Steps
1. **Optional 2-minute check:** Test at 10 kHz with DCC track power ON and **only `0x42`'s signal wires unplugged** (keeping `0x42` + servo `102`) to verify whether a specific `0x42` signal lead is coupling DCC EMI.
2. **Recommended hardware step:** Install a single **TCA9548A / PCA9548A** at the Mega to split the 4 m bus into isolated ~2 m sub-buses (and update `myHal.cpp` with DCC-EX mux addresses). If DCC EMI still affects a 2 m sub-bus, upgrade to **PCA9615** (to keep EX-RAIL) or **RS-485 C/MRI** (if moving logic to JMRI).
3. **Optional power hardening:** Add 470–1000 µF electrolytic capacitors across `V+` and `GND` at each PCA9685 screw terminal to absorb servo current spikes.
