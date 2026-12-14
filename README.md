# FpcFingerprint (`WinShengFpc`)

> [!CAUTION]
> **分发声明：请勿将本项目及其发布文件发布或转载至酷安，严禁使用任何中国的网盘进行分发。**

Native ARM64 Windows 11 WBDI Fingerprint Driver (`WinShengFpc.sys`) and Windows Biometric Framework (WBF) Engine Adapter (`WinShengFpcEngine.dll`) for the side-mounted FPC1553 sensor on **Xiaomi Pad 6S Pro 12.4 (`sheng`, Qualcomm SM8550)**.

## Architecture

- **`WinShengFpc.sys`**: Freestanding ARM64 WDM WBDI driver (`ROOT\SHENG_FPC`) exposing `GUID_DEVINTERFACE_BIOMETRIC_READER` to `WbioSrvc`.
  - Controls `GPIO 40` (IRQ) and `GPIO 41` (active-low RESET) via SM8550 TLMM, plus `ldob9` (`3.3V` NPM) via AOP `cmd-db` + `APPS_RSC` RPMh.
  - Communicates directly with Qualcomm QTEE (`fpcsheng` TA and `keymaster64` Gatekeeper) over SMCInvoke + SHMBridge, acquiring RPMB listener `0x2000` only transiently during enrollment authorization to coexist cleanly with `NanosicKeyboard`.
  - Persists the encrypted multi-finger template database atomically to `C:\Windows\System32\drivers\winsheng_fpc.db` (with `.bak` fallback) and writes capped (64 KiB) diagnostic logs to `C:\Windows\System32\drivers\winsheng_fpc.log`.
- **`WinShengFpcEngine.dll`**: WBF Engine Adapter (`C:\Windows\System32\WinBioPlugins\WinShengFpcEngine.dll`, built with `FORCE_INTEGRITY`) bridging `WbioSrvc` to vendor `IOCTL_BFP_*` commands.

## Wake-on-Touch (Modern Standby)

Since v1.0.50.0 the driver supports waking the display with a finger touch while the screen is off (Modern Standby S0ix):

- A dedicated low-power monitor thread polls the FPC1553 IRQ GPIO (10 Hz, 20 ms debounce, 3 s cooldown) **only** while all displays are off; it issues no QTEE SMCs and does no file I/O in the polling loop, and sleeps infinitely whenever the display is on or the device is in D3/system sleep.
- On a confirmed touch it notifies `ShengKeys.sys` ([`SharkyWoA/QcomPower`](https://github.com/SharkyWoA/QcomPower) v2.2.4.0+) through the shared kernel callback object `\Callback\ShengFpcWake` (contract: `src/WinShengFpcWakeIpc.h`, kept byte-identical in both repos). ShengKeys emits the same HID **System Wake Up** report used for Hall lid-open, which turns the display on through the Windows input stack.
- The `GUID_CONSOLE_DISPLAY_STATE` DISP_ON callback then clears the S0ix park, and the parked capture IRP resumes through the normal resume-recovery path so the same touch continues into a Windows Hello unlock.
- Both drivers must be updated together for wake-on-touch; each driver alone keeps its previous behavior (FPC parks in S0ix; Keys ignores an absent notifier).

## Firmware Requirement

`fpcsheng.elf` (or `fpcsheng.mbn`) is proprietary Xiaomi/FPC/Qualcomm firmware and is **not** distributed in this repository. Copy it from your device's vendor firmware partition to:

```text
C:\Windows\System32\drivers\fpcsheng.elf
```

## Build & Install

Requires `SM8550Kit` (`SM8550KIT_DIR` env var or `../SM8550Kit`) and Zig/Clang:

```powershell
python build_fpc.py
```

The packaged driver (`WinShengFpc.sys`, `WinShengFpcEngine.dll`, `WinShengFpc.inf`, `WinShengFpc.cat`, and `install_on_tablet.bat`) is generated under `out/WinShengFpc_pkg/`.

Part of [`SharkyWoA/SharkyWoA-sheng`](https://github.com/SharkyWoA/SharkyWoA-sheng).

## License

This project is free software: you can redistribute it and/or modify it under the terms of the **GNU Affero General Public License** as published by the Free Software Foundation, either **version 3** of the License, or (at your option) any later version (`AGPL-3.0-or-later`).

This program is distributed in the hope that it will be useful, but **WITHOUT ANY WARRANTY**; without even the implied warranty of **MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE**. See the [LICENSE](LICENSE) file for the full GNU Affero General Public License v3.0 text.
