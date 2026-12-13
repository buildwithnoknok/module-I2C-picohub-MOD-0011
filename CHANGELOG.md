# Changelog - noknok PicoHub (MOD-0011)

Newest first. One entry per version bump, written in the same commit as the bump. Format:
`## <version> - <date>` then `- DEV-xx - what changed and why. Breaking: yes/no.`
Convention: Confluence "Development Conventions" (SD space, page 120160257).

## Hardware rev 1.1 (design files, not ordered) - 2026-12-13

- DEV-201 - C35 (TPS54302 EN delay) 22 nF -> 100 nF: the 5 V buck now self-starts after ~170 ms instead of
  ~38 ms, so the power manager (its app runs after ~60 ms) pulls EN low first and holds the rail off through
  PD negotiation; rev 1.0 lost that race and every module saw a ~60 ms power pulse on a cold start (DEV-195).
  Still self-starts if the firmware never runs. Same 0603 50 V X7R part as the other 0.1 uF caps (BOM line 1,
  13 pcs; the 22 nF line is gone). Schematic note on the power sheet, PCB value/field, docs/spec.md. Firmware
  0.3.1's "leave it on if already up" stays for rev 1.0 boards. Breaking: no.

## Bench tools - 2026-12-04

- DEV-202 - `firmware/test/bl_x035_bench.py` 1.1.0: when the X035 restarts unassigned at `0x7F`
  (after an update, a BOOT or a J1 replug), `find_hub()` gives it the address the brain's Store saved
  for its UID (read once, read-only, through noknok.py). Before this, the helper picked its own
  address: the hub then answered at 0x08 while the brain looked at 0x09, which looked like a silent
  power manager until J1 was replugged. New `brain_in_step()` check at the end of `update()` and
  `info()`, regression `addr_check()`. Docs: every SWD session (`minichlink -e`, `-b` or no flag)
  warm-resets the X035 (bench, 4 Dec 2026); the address survives, the rest restarts, so read over I2C
  before reading over SWD. No firmware change. Breaking: no.

## 0.4.1 - 2026-11-24

- DEV-287 - I2C: every write is decoded exactly once. The receive buffer was only cleared when the
  next transaction started, so a command written without reading its result (e.g. `0x22` RESET_PICO
  from a bench script) stayed in the buffer and was decoded again at a later STOP: the Pico was reset
  again on its first bus traffic after each boot, a boot loop that only a power cut ended. The
  interrupt now handles STOP first, decodes, then clears the buffer; a write whose STOP arrives
  together with the next transaction's address is no longer lost either. Reading the result byte
  (as `NoknokPicoHub` does) was never affected. Application only, no bootloader change. Breaking: no.
- Image size 17,640 B, crc32 a04c3d52 (0.4.0: 17,560 B, 28fab89d). Built on the bench host (ch32fun 95030fd,
  gcc 14.2.0), which rebuilds the 0.4.0 source byte-identical to 28fab89d. Full SWD image rebuilt.

## 0.4.0 - 2026-11-23

- DEV-285 - ONE 0.4.0: the DEV-143 branch (`dev-143-picohub-040`, image crc32 9fb8cb0b) and the
  DEV-21 branch (`dev-21-getid-0xb4`, image crc32 88449cf3) each built their own "0.4.0" with only
  half of the features. This build has both, so the brain's GET_ID gate (noknok.py 1.29+, PicoHub
  >= 0.4.0 must answer 0xB4) and the 12 V / fixed-voltage features work together. The two earlier
  0.4.0 images are withdrawn: do not flash them. Breaking: no.
- DEV-21 - answers the new standard command `0xB4` GET_ID (ADR-005): write `[0xB4]`, the next read
  returns the 10-byte identity `[UID x8][0x07][CRC8]`, identical to the 0x7F enumeration reply;
  decoded in the I2C ISR at STOP like every command. `0xB1` and `PROTOCOL_VERSION` unchanged. The app
  header stays 16 bytes: the X035 stage-1 1.1.0 (DEV-22) would report the fixed type 0x07 at 0x7E, but 1.1.0 is withdrawn (DEV-317) and not served; the released stage-1 1.0.0 does not answer 0xB4.
- DEV-143 - 12 V is a demand level: the input voltage now steps 9 -> 12 -> 15 -> 20 V, using only
  the levels the charger offers, and only up to a level that gives at least 10 % more power than the
  current one. Many 20 W chargers offer 9 V/2.22 A and 12 V/1.67 A (both 20 W); a step to 12 V there
  put a 1.8 A load over the 12 V current limit (bench: over-current fault), so the board now stays at 9 V.
- DEV-143 - `0x23 SET_MIN_INPUT_VOLTAGE` also accepts 12. A minimum counts as met only when the
  charger offers exactly that level (0.3.x answered 0 for 15 V on a 9/20 V charger and stayed at 9 V);
  otherwise result 2 and notice 0x20, and the board takes the highest level below it.
- DEV-143 - New `0x24 SET_FIXED_INPUT_VOLTAGE` (0 = off, 9, 12, 15, 20): holds the contract at exactly
  that level and ignores demand and the minimum. A level the charger does not offer: result 2, notice
  0x40, and the board stays on its demand level (never a substitute voltage). Status inputs bit 0x20 =
  fixed level set. Survives a Pico reboot and an X035 warm reset (also a bootloader visit); a power loss
  clears it. Breaking: no (0.3.x keep cells are read as "no fixed level").
- Image size 17,560 B, crc32 28fab89d (0.3.1: 16,768 B). Built on the bench host (ch32fun 95030fd, gcc 14.2.0); the same
  host rebuilds the dev-143 source byte-identical to its released image (9fb8cb0b).

## Full image - 2026-11-19

- DEV-197 - `firmware/bin/picohub_swd.bin` (the full SWD image, unchanged) is now recorded in `firmware/full.json` and checked by `tools/mk_full_image.py --check`. Built from released parts by the new `tools/mk_full_image.py`; `--check` fails when the full image no longer matches `firmware/index.json`, which still points at the app-only OTA image. README: how to flash it, and why the app image must never go to `0x08000000`. No firmware change. Breaking: no.

## 0.3.1 - 2026-11-05

- DEV-195 - Cold start: the 5 V buck is no longer switched off when it is already running. C35 (22 nF)
  lets the TPS54302 self-start ~38 ms after power-up, but this app only runs after ~60 ms (WCH
  factory bootloader + noknok bootloader first), so the PD-negotiation hold switched a running rail
  off: every module got a ~60 ms power pulse, ~0.5 s at ~0.2 V and a second power-up (scope, old Pi4
  rig, 3 of 3 cold starts). The noknok Display's CH32V003 sometimes stayed dead after that (DEV-195).
  Now the app reads V_5V first: at or above 1.5 V the rail stays on and PD negotiates with the board
  running (the same as a board without firmware and as a warm start); below, the hold works as
  before. Scope after the change: one clean ramp. Hardware follow-up: rev 1.1 C35 = 100 nF (DEV-201)
  gives the hold its time back. Not yet tested with a PD charger (9-20 V). Breaking: no.

## Housing profile - 2026-10-29

- DEV-171 - New `mechanical/housing.json` (schema noknok-housing/1) for the housing configurator,
  derived from the rev 1.0 KiCad PCB: 80 x 40 outline, 8 edge mounting holes, USB-C POWER (S) and
  HOST (N), 4 JST-SH ports, plugged-in Pico 2 W as a keepout, full-board vent grille. clearance_top 18 mm up to the Pico's debug connector.
  Firmware unchanged. Breaking: no.

## 0.3.0 - 2026-10-19

- DEV-124 - Field update over I2C: the power manager now runs behind the noknok I2C bootloader
  (stage-0 + stage-1, CH32X035 port, flash layout 3; built in repo `module-I2C-bootloader`).
  `0xB0 ENTER_BOOTLOADER` now works (result 0, then a reset into the bootloader at 0x7E); the brain
  updates the app like any noknok module (`firmware/index.json`, layout 3). The image carries an app
  header (`NKA1`, target `X035`, layout 3) so the bootloader refuses an image for another chip. The
  boot-attempt counter is cleared when the brain assigns or reaches the address (three watchdog
  resets in a row without that park the board's power manager in the bootloader). After a visit to
  the bootloader the app keeps the brain's wishes but enumerates again at 0x7F, like every module
  after an update. `bin/picohub_swd.bin` is now the full factory image (stage-0 + stage-1 + app +
  metadata, built with the bootloader repo's `mk_full.py --chip x035`); `tools/mk_swd_image.py`
  (the old jump stub) is gone. Bench test `test/bl_x035_bench.py`. Breaking: a board with the 0.2.0
  jump-stub image needs one SWD flash of `bin/picohub_swd.bin` (rev 1.0 bench boards only).

## 0.2.0 - 2026-10-19

- DEV-122 - The power manager is now a standard noknok I2C module on bus A (`src/i2c_module.h`):
  enumerates at 0x7F as type 0x07, 4-byte GET_VERSION, GET_STATUS (20 B + CRC8), GET_SOURCE_CAPS,
  CLEAR_FAULTS, SET_RAIL (bus B, J2, MEZZ_EN wishes; the board's interlocks always win), CYCLE_RAIL
  (bus A only as a timed, self-restoring cycle) and RESET_PICO (both need key 0x5A),
  SET_MIN_INPUT_VOLTAGE (15/20 V or none). Input voltage chosen by demand (9 -> 15 -> 20 V and back,
  placeholder thresholds); three heat sheds in 10 min suspend MEZZ_EN and the minimum until cleared.
  The assigned address and the brain's wishes survive an X035 watchdog reset. Command map in
  `firmware/readme.md`; bench tests `test/picohub_i2c_test.py` (22 checks) and
  `test/conductor_enum_test.py`. Spec section 6: MEZZ_EN gating is now mandatory for mezzanines
  powered from cluster A. Breaking: no.

## 0.1.0 - 2026-10-19

- DEV-121 - First power-manager firmware for the CH32X035 (`firmware/src/`, ADR-004). USB-PD sink:
  cold start holds the 5 V buck through negotiation, takes 5 V, releases the buck, then steps to 9 V
  (9 V contract ~650 ms after power-up on the bench); any charger works, a 5 V-only one runs the board
  with a "limited power" notice. Warm resets (watchdog, debugger) never touch the buck and re-read the
  charger with a PD soft reset. J2 VBUS only with a sink on its CC lines and no mezzanine present (and
  >= 1.5 A on a 5 V-only source); MEZZ_EN on with MEZZ_PRESENT, off on MEZZ_FAULT. Protection:
  input over-current, temperature (notice / shed / buck off, no voltage step-down), 5 V under-voltage,
  3 sheds in 10 min suspend MEZZ_EN; thresholds are placeholders until the load tests. Status LED,
  ~1 s watchdog, PD event log in RAM. App linked at 0x1400 (noknok bootloader app base) behind a jump
  stub. Vendored ch32fun USB-PD library with two bench-found fixes: never transmit while the GoodCRC
  for the source's capabilities is still going out, and 20 us comparator settling so a source on CC2
  (plug turned over) is detected. Breaking: no.

## Bring-up firmware 0.0.2 - 2026-10-17

- DEV-117 - RAM boot log (every reset cause since power-up, printed in the banner). A cold start is now
  recognised by the POWER-ON flag: the X035 factory bootloader starts the app with a software reset at
  every power-up, so 0.0.1 mistook a cold start for step 2. Watchdog text corrected to ~5.6 s (IWDG runs
  from HSI/1024). Breaking: no.

## Bring-up firmware 0.0.1 - 2026-10-17

- DEV-117 - First firmware for the CH32X035: bench bring-up only (`firmware/bringup/`), not the
  power-manager firmware. Runs the PC17/BOOT warm-reset test on its own at power-on (cold start,
  then software reset, then watchdog reset), leaves every control line at its hardware default
  until a command is typed, toggles EN_A / EN_B / EN_USB / MEZZ_EN / EN_BUCK and pulses
  PICO_RUN on command, and prints V_IN, V_5V, I_IN, CC sense and the NTC board temperature over
  the debug link. Run on the bench 17 Oct 2026: BOOT/warm-reset test PASS. Breaking: no.
