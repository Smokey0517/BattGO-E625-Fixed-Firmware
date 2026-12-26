# ISDT E625 Custom Firmware

Custom firmware for the **ISDT BattGO E625** 6‑channel 1S LiPo/LiHV charger that
remaps the two front buttons into a faster, VIFLY‑WhoopStor‑style control scheme
and restricts the voltage/current options to a sensible set for whoop and
micro‑quad packs.

Built by reverse‑engineering the factory firmware (v1.1.0.16). Only the button
handling, the selectable ranges, and the power‑on behavior are changed — the
charge‑control, constant‑voltage termination, and all safety logic are
untouched.

> ⚠️ **This firmware controls battery charge voltage and current.** A bad flash
> or a bug can overcharge a cell and cause a fire. Read the
> [Safety](#safety) section and bench‑test before charging a real pack.

---

## Features

| | Short press | Long press (~0.8 s) |
|-----------|-------------------------|---------------------|
| **START/STOP button** | change **current** | **start / stop** charging |
| **ADJUST button** | change **voltage** | **mute** (silent toggle) |

- **Voltage options:** 3.85 V (storage) and 4.35 V (LiHV full) — toggles between the two
- **Current options:** 0.3 A → 1.0 A in 0.1 A steps (wraps 1.0 → 0.3)
- **Persistent:** remembers the last voltage/current you charged with across power cycles
- **Snappier input:** the factory firmware ignored presses held 0.5–0.8 s; the
  short‑press window is widened so every press below the long‑press threshold registers

Everything else (per‑channel charging, CV/termination, temperature and input
checks, the display) is the stock v1.1.0.16 behavior.

---

## Hardware

| | |
|---|---|
| Charger | ISDT BattGO E625, mainboard `E625-MB_V1.0.0.6` |
| MCU | **WCH CH58x** (Qingke RISC‑V, RV32IMC, with BLE) |
| Per‑channel charger ICs | SouthChip SC89330 buck × 6 |
| Firmware base | ISDT factory `Firmware.fwd` v1.1.0.16 |
| App flash region | `0x1000` (behind a resident bootloader at `0x0`) |

The update only writes the application region at `0x1000`; the bootloader is
never touched, so a bad app flash is always recoverable.

---

## Install (recommended: portable updater)

ISDT's own updater (ISD Go) has no "open a file" option — it only downloads the
firmware from the internet and flashes that. This repo ships a **patched copy of
ISD Go** with the download disabled, so it flashes the `Firmware.fwd` that sits
next to it.

1. Download/clone this repo (or the release zip) and keep every file in the
   `updater/` folder together:
   ```
   updater/
   ├── ISD Go.exe            # patched: flashes the local Firmware.fwd
   ├── Newtonsoft.Json.dll   # required
   ├── ISD Go.exe.config     # required
   └── Firmware.fwd          # the custom firmware
   ```
2. **Double‑click `ISD Go.exe`** (open it directly, not via a shortcut).
   - If Windows SmartScreen warns, click **More info → Run anyway**.
   - Requires .NET Framework 4.8 (built into Windows 10/11).
3. Leave the internet connected, and plug the E625 into the PC with a **USB‑C**
   cable.
4. Start the update the normal way (**Check for updates / Update**). If it says
   the charger is already up to date, use the **repair/update** prompt — that
   flashes the local file too.
5. Watch the charger's screen: it shows progress, verifies, and reboots into the
   new firmware.

> The patched updater reads `Firmware.fwd` from its **own folder**, so there is
> nothing to copy into Documents and no paths to edit.

---

## Install (advanced: WCH ISP)

If you'd rather flash over the chip's USB bootloader instead of using ISD Go,
the board exposes `BOOT / 3V3 / RX / TX / DP / DM` test pads.

> ⚠️ The WCH ISP bootloader writes the **whole user flash from `0x0` and usually
> full‑erases first.** The E625's own bootloader lives at `0x0`–`0x1000` and is
> **not** included here. Flashing the raw app at `0x0`, or a full‑erase, can wipe
> that bootloader with no backup. Only go this route if you can first read/back
> up the full flash, and flash the app at offset **`0x1000`**. For most people
> the ISD Go route above is safer.

Tools:
- [`wchisp`](https://github.com/ch32-rs/wchisp) (open‑source CLI) or ISDT's
  path via ISD Go.
- Enter the bootloader by holding **BOOT** while plugging in USB (DP/DM), then
  `wchisp info` to confirm the CH58x is detected.
- `firmware/E625_app_0x1000.bin` is the decrypted application image; it loads at
  `0x1000`.

---

## Reverting to factory firmware

1. Replace `Firmware.fwd` in the `updater/` folder with
   `firmware/REVERT_stock_Firmware.fwd` (rename it to `Firmware.fwd`).
2. Run the patched `ISD Go.exe` and flash again.

Or just run the **original** ISD Go online — it will re‑download and flash the
stock firmware.

---

## Safety

This firmware sets charge voltage and current, so verify it on the bench before
trusting it with a pack:

1. Power the charger from USB‑C with **no battery connected**.
2. Confirm the screen boots and shows a voltage/current.
3. **Short‑press ADJUST** — voltage should toggle 4.35 V ↔ 3.85 V.
4. **Short‑press START/STOP** — current should step 0.3 → 0.4 … → 1.0 → 0.3.
5. **Long‑press ADJUST** (~1 s) — mute should toggle.
6. **Long‑press START/STOP** (~1 s) — should start a charge (use a 1S cell or a
   suitable load on a port) and stop on a second long‑press. Confirm it charges
   to the **set voltage** and terminates there.
7. Only then charge 1S cells you can afford to lose, in a fire‑safe location,
   supervised.

If anything behaves unexpectedly, re‑flash the stock firmware immediately.

---

## How it works (technical notes)

The factory `.fwd` is a lightly obfuscated container, not a plain image:

- **Container:** 32‑byte little‑endian header (`TFileHeadInfo`) + payload.
- **Cipher:** a 32‑bit stream XOR over the payload. The key is **not secret** —
  it travels in the file's own header:
  ```
  plaintext = ciphertext XOR key
  key       = ((key + step) & 0xFFFFFFFF) XOR step      # step = header.EncryptionKey
  ```
  with `key` seeded from `header.FileCheckSum`.
- **Integrity:** the sum of all plaintext 32‑bit words (mod 2³²) must equal
  `header.FileCheckSum`. The build tool recomputes this after patching, so the
  device accepts the modified image like a factory one.

The decrypted payload is a WCH CH58x RISC‑V application. The changes are a
handful of in‑place instruction patches in the home‑screen input handler
(current/voltage step logic, the start/stop toggle, the short‑press timing
window, and the power‑on default), plus two swapped entries in the button
event‑dispatch jump table. Each change was verified by re‑decompiling the
patched image.

The patched ISD Go updater is the stock `.NET` executable with its three
`WebClient.DownloadFile` calls neutralized and its firmware path changed from
`Documents\Firmware.fwd` to a relative `Firmware.fwd` (its own folder).

### Repo layout

```
firmware/
  E625_v1.1.0.16_custom.fwd        # flashable custom firmware
  REVERT_stock_Firmware.fwd        # untouched factory firmware
  E625_app_0x1000.bin              # decrypted app image (for WCH ISP, loads at 0x1000)
updater/
  ISD Go.exe                       # patched ISD Go (flashes local file)
  Newtonsoft.Json.dll
  ISD Go.exe.config
  Firmware.fwd                     # = custom firmware, placed for the updater
tools/
  isdt_fwd_tool.py                 # decrypt / re-encrypt (+ checksum) .fwd files
README.md
```

### `isdt_fwd_tool.py`

```
python isdt_fwd_tool.py info     <file.fwd>          # print the header
python isdt_fwd_tool.py decrypt  <in.fwd>  <out.bin> # decrypt + verify checksum
python isdt_fwd_tool.py encrypt  <in.bin>  <out.fwd> # recompute checksum + re-encrypt
```

---

## License

The original work in this repository — the firmware‑patching tool
(`isdt_fwd_tool.py`), the documentation, and the specific binary patches
developed here — is licensed under the [MIT License](LICENSE).

The MIT License does **not** cover the third‑party components. The custom
firmware is a **derivative work** of ISDT's factory firmware, and the patched
`ISD Go.exe` is ISDT's updater with a few instructions modified — both remain
ISDT's copyrighted software, included here only to enable interoperability and
modification of hardware you own. `Newtonsoft.Json.dll` is © James Newton‑King,
MIT‑licensed, and redistributed unmodified. See [`NOTICE`](NOTICE) for the full
breakdown.

## Disclaimer

This is an **unofficial, community modification**. It is **not** affiliated
with, authorized by, or endorsed by ISDT. Flashing custom firmware voids your
warranty and is done **entirely at your own risk** — including the risk of
battery fire from incorrect charge settings. The software is provided "as is",
with no warranty of any kind.

"ISDT" and "BattGO" are trademarks of ShenZhen ISDT Technology Co., Ltd.;
"VIFLY" and "WhoopStor" are trademarks of VIFLY. All trademarks are the property
of their respective owners and are used here only for identification and
compatibility (nominative use), without implying endorsement.
