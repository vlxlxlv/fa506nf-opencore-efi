# ASUS TUF Gaming A15 (FA506NF) — OpenCore EFI for macOS 15 Sequoia

Ready-to-use **OpenCore 1.0.8** EFI for the **ASUS TUF Gaming A15 FA506NF** (**AMD Ryzen 5 7535HS + Radeon 680M + NVIDIA RTX 2050 Laptop**), running **macOS 15.8.3 Sequoia (Build 24H241)** with Metal acceleration on the **AMD Radeon 680M iGPU** via [Radeonized](https://github.com/vlxlxlv/Radeonized) and optional isolated **NVIDIA RTX 2050** acceleration via [NullMoth](https://github.com/nullmoth/nvidia-macos-driver).

> **Before you boot:** generate your own SMBIOS serials (step 3 below). `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` in `EFI/OC/config.plist` are intentionally blanked.

## Hardware

| Component | Hardware | PCI / USB ID |
|---|---|---|
| Model | ASUS TUF Gaming A15 FA506NF, BIOS `FA506NF.309` | — |
| CPU | AMD Ryzen 5 7535HS, Zen 3+ "Rembrandt-R", 6C/12T | — |
| iGPU | AMD Radeon 680M (RDNA 2, Rembrandt), 2–3 GB UMA recommended | `1002:1681` (rev `0x000b`) |
| dGPU | NVIDIA GeForce RTX 2050 Laptop (GA107), 4 GB GDDR6 | `10de:25ad` |
| RAM | 16 GB DDR5 | — |
| Display | 15.6" 1920×1080 144 Hz, eDP wired to **AMD iGPU** | — |
| Storage | Samsung PM9C1a 512 GB NVMe | — |
| Wi-Fi | Realtek RTL8852BE | `10ec:b852` |
| Bluetooth | Realtek USB Bluetooth Radio (`XHC1 HS03`) | `13d3:3571` |
| Ethernet | Realtek RTL8111 Gigabit LAN | `10ec:8168` |
| Audio | Realtek ALC256 on AMD HD Audio (`layout-id=13`) | `1022:15e3` |
| Internal Mic | AMD ACP Digital Microphone (DMIC) | `1022:15e2` |
| Keyboard | PS/2 internal keyboard + ASUS I2C (`ITE5570`) | `0b05:19b6` |
| Touchpad | ELAN1203, HID over I2C (`\_SB.I2CB.TPD2`) | `04f3:307a` |
| Webcam | Shine-optics USB 2.0 HD UVC WebCam (`XHC0 HS04`) | `3277:0029` |

### GPU Output Routing

The FA506NF has **no MUX switch**, so display outputs are physically split between the two GPUs:

| Output | Wired GPU | Driver in macOS |
|---|---|---|
| Internal panel (`eDP-1`, 144 Hz) | **AMD Radeon 680M** | [Radeonized](https://github.com/vlxlxlv/Radeonized) (`RembrandtGPU.kext` + `RBAMDFramebuffer.kext`) |
| External HDMI & USB-C DisplayPort | **NVIDIA RTX 2050 Laptop** | [NullMoth](https://github.com/nullmoth/nvidia-macos-driver) (installed in `/Library/Extensions`) |

## Status

| Feature | Status | Details |
|---|---|---|
| Boot, install, recovery, dual-boot (Windows 11) | ✅ | OpenCore 1.0.8, OpenCanopy (`GoldenGate`), AMD Vanilla patches (6-core), SMBIOS `MacBookPro16,2` |
| AMD Radeon 680M acceleration, 144 Hz, brightness | ✅ | Custom Darwin 24 (`macOS 15.8.3`) `glcave` build of `RembrandtGPU.kext` + `RBAMDFramebuffer.kext` |
| Hardware video decode (HEVC) | ✅ | Enabled via `-rbgpuhevc` |
| NVIDIA RTX 2050 (external display / opt-in Metal) | ⚠️ | Works via NullMoth v3.1 with strict opt-in allowlist; keep desktop & Electron apps on iGPU |
| Wi-Fi (Realtek RTL8852BE) | ✅ | `AirPort_RTW89.kext` + `IOSkywalkFamily` + `IO80211FamilyLegacy` (`-rtw89nowpa3`) |
| Ethernet (Realtek RTL8111) | ✅ | `RealtekRTL8111.kext` |
| Bluetooth (Realtek USB `13d3:3571`) | ⚠️ | `BlueToolFixup` + `BTSmpFixup`; works on **cold boot** (lost on warm reboot from Windows) |
| Audio (speakers & 3.5 mm jack) | ✅ | `AppleALC.kext` (`layout-id=13`) |
| Keyboard & Touchpad (`ELAN1203`) | ✅ | `VoodooPS2Controller` + `VoodooI2C` / `VoodooI2CHID` (`-vi2c-force-polling`) |
| USB ports & external USB mouse | ✅ | Custom `UTBMap.kext` + `XhciNudge.kext` (fixes AMD Rembrandt single-MSI mouse stutter) |
| Webcam | ✅ | Works in QuickTime, Chrome, Zoom, Telegram (avoid Photo Booth) |
| Battery percentage & AC status | ✅ | `VirtualSMC` + `ECEnabler` + `SMCBatteryManager` |
| NVMe storage | ✅ | `NVMeFix.kext` |
| Hardware video encode (H.264 / HEVC) | ❌ | Unsupported; screen recording falls back to CPU software encoding |
| Internal digital mic (`AMD ACP DMIC`) | ❌ | Unsupported on macOS; use 3.5 mm, USB, or Bluetooth mic |
| CPU temp / fan RPM sensors | ❌ | `SMCAMDProcessor` does not support Rembrandt (Family 19h Model 44h) |
| Sleep / Wake (`S0ix` Modern Standby) | ❌ | Unsupported on AMD laptops; disable sleep (`pmset -a sleep 0 displaysleep 0`) |

## Install

1. **BIOS settings:**
   - Disable **Secure Boot** and **Fast Boot**.
   - Tested on BIOS `FA506NF.309`.
2. **Increase UMA Framebuffer (strongly recommended):**
   - Stock UMA VRAM (512 MB) is too small for macOS Sequoia + 144 Hz + Electron apps and causes severe lag/texture thrashing.
   - Use **Smokeless_UMAF** on a FAT32 USB stick to set UMA Framebuffer Size to **2 GB** (best RAM balance on 16 GB) or **3 GB** (maximum GPU headroom).
3. **Generate SMBIOS:**
   - Generate a `MacBookPro16,2` serial set with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) or `macserial`.
   - Fill `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` (6 bytes) under `EFI/OC/config.plist → PlatformInfo → Generic`.
   - Verify the serial is **invalid / not registered** on Apple's coverage check before signing into iCloud.
4. **Copy `EFI/` to your ESP:**
   - On a clean USB installer, copy the entire `EFI/` folder.
   - On an existing Windows dual-boot SSD, copy `EFI/OC` to your ESP (preserving Windows' `EFI/Microsoft` and `EFI/BOOT`) and register `\EFI\OC\OpenCore.efi` as a UEFI boot entry.
5. **Post-install framebuffer (`RBAMDFramebuffer.kext`):**
   - `RembrandtGPU.kext` is already bundled in this EFI, while `RBAMDFramebuffer.kext` installs into `/Library/Extensions` and must be built into the Auxiliary Kernel Collection (`AuxiliaryKernelExtensions.kc`) via `kmutil`:
     ```bash
     sudo kmutil create -n aux -a x86_64 --allow-missing-kdk \
       -B /System/Library/KernelCollections/BootKernelExtensions.kc \
       -S /System/Library/KernelCollections/SystemKernelExtensions.kc \
       -A /Library/KernelCollections/AuxiliaryKernelExtensions.kc \
       -r /Library/Extensions
     ```
   - Disable sleep to prevent black-screen hangs:
     ```bash
     sudo pmset -a sleep 0 displaysleep 0
     ```

The boot picker uses **OpenCanopy (`GoldenGate`)** with silent Apple logo boot (`-v` is removed). Press **Space** in the picker to show auxiliary entries (Recovery, Reset NVRAM). Add `-v` back to `boot-args` if you need to troubleshoot boot issues.

## AMD Radeon 680M (Radeonized)

This EFI bundles a custom **Darwin 24 (macOS 15.8.3)** build of `RembrandtGPU.kext` from [vlxlxlv/Radeonized](https://github.com/vlxlxlv/Radeonized) (commit `d3fbdaa`), which adds exact OpenGL/ANGLE swizzle cave offsets (`RB_GLCAVE_DARWIN=24`) for macOS 15.8.3.

Key `boot-args` already configured in `config.plist`:
- `-rbgpufbnative -rbgpufbmodes` — native internal eDP panel modes (1920×1080 @ 144 Hz / 60 Hz)
- `-rbgpuhevc` — enables hardware HEVC video decoding
- `rbgpuschedtickus=2000` — reduces GPU scheduler tick latency for smoother UI responsiveness

## NVIDIA RTX 2050 Laptop (Optional — NullMoth v3.1)

NullMoth's kexts (`NVRM`, `NVAccel`, `NVRMFB`, `NVRMAGDC`, `NVMTLDriver.bundle`) are **not** included in this EFI; they install into `/Library/Extensions` and `/Library/GPUBundles` inside macOS.

This EFI already includes the required `boot-args` and SIP/AMFI flags for NullMoth:
- `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth`
- `amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0`
- `csr-active-config = 430a0000`

**Important recommendations if you install NullMoth:**
- **Use strict opt-in in `/Library/GPUBundles/nvmtl-allow.txt`** (never put `*` or Electron apps like VS Code / Antigravity / Chrome in the allowlist). Because the internal panel is wired to the AMD iGPU, routing desktop/Electron apps through the RTX 2050 triggers cross-GPU PCIe copies and visual glitches. Keep the RTX 2050 strictly for external HDMI/USB-C monitors or specific 3D/Metal compute apps.
- Apply NullMoth tuning via a LaunchDaemon after `NVAccel.kext` loads:
  ```bash
  sudo sysctl -w debug.nvaccel_iop_flip=1
  sudo sysctl -w debug.nvaccel_surface_gpu_on=0
  ```
- If you do **not** install NullMoth, you may remove `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth` from `boot-args`.

## Adjustments Specific to This Laptop

### ACPI (`EFI/OC/ACPI`)

| SSDT | Purpose |
|---|---|
| `SSDT-EC.aml` | Fake `EC` device required for macOS power management |
| `SSDT-USBX.aml` | USB power delivery properties |
| `SSDT-HPET.aml` | Fixes IRQ conflicts (`HPET _STA`/`_CRS`, `PIC`, `TMR`, `RTC0` patches) for audio & timers |
| `SSDT-XOSI.aml` | Spoofs `_OSI` → `XOSI` so I2C touchpad (`TPD2`) and ACPI devices initialize properly |
| `SSDT-CPUR.aml` | Exposes CPU processor objects for AMD Zen 3+ |

### USB Map (`UTBMap.kext`) & Mouse Stutter Fix

| Controller | Ports | Mapped Device / Type |
|---|---|---|
| `XHC0` (`1022:161d`) | `HS01`, `HS02`, `HS03`, `SS01`, `SS02` | External USB-A / Hub ports |
| `XHC0` (`1022:161d`) | `HS04` | Internal USB 2.0 HD UVC WebCam (`3277:0029`) |
| `XHC1` (`1022:161e`) | `HS01`, `HS02`, `SS01`, `SS02` | External USB-A ports |
| `XHC1` (`1022:161e`) | `HS03` | Internal Realtek Bluetooth Radio (`13d3:3571`) |

- **`XhciNudge.kext` (`xhcinudge=1`):** AMD Rembrandt USB controllers (`1022:161d` / `1022:161e`) suffer from a single-MSI XHCI interrupt stall under macOS that causes external USB mice to stutter severely. `XhciNudge.kext` permanently resolves this.

### Touchpad (`ELAN1203`)
- Uses `VoodooI2C.kext` + `VoodooI2CHID.kext` with `-vi2c-force-polling`.
- **Do not enable `AsusSMC.kext`** — it triggers a 1000 ms I2C timeout on `\_SB.I2CB.TPD2` at boot and breaks the touchpad.

### Audio & Wi-Fi / Bluetooth
- **Audio:** `layout-id=13` injected on `PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x6)` for Realtek ALC256.
- **Wi-Fi:** Realtek RTL8852BE uses `AirPort_RTW89.kext` with `-rtw89nowpa3` (connect using WPA2 networks).
- **Bluetooth:** `BlueToolFixup.kext` + `BTSmpFixup.kext` with `-btlfxallowanyaddr -btlfxboardid -btsmpforce`.

## Known Issues, Bugs & Limitations

1. **No Sleep / Wake:** AMD `S0ix` Modern Standby is not supported in macOS. Waking from sleep causes a black screen or kernel panic. Keep `sleep 0` and `displaysleep 0`.
2. **No Hardware Video Encoding:** While HEVC hardware decoding works, both H.264 (`-12908`) and HEVC (`-12903`) hardware encoding fail in VideoToolbox. Screen recording (OBS `x264 veryfast` or QuickTime) works smoothly via CPU software encoding on the 7535HS, with higher CPU/fan usage.
3. **Radeon 680M MSAA & Legacy OpenGL Bugs:** MSAA color resolve returns black on Radeonized (`Chess.app` and `WebGL` with `antialias: true` render blank). Legacy OpenGL apps such as **Photo Booth** crash in `gldUpdateDrawFramebuffer`; use QuickTime Player, Chrome, Zoom, or Telegram for the webcam instead.
4. **Live / Dynamic Sequoia Wallpapers:** Video/live wallpapers (`WallpaperSequoiaExtension`) display tiled swizzle artifacts under Radeonized. Use a **static wallpaper**.
5. **Bluetooth Warm-Reboot Bug:** Restarting directly from Windows into macOS leaves the Realtek BT chip powered in Windows firmware state (`State: Off`). Performing a full **Shut Down** (cold boot) restores Bluetooth immediately.
6. **No Internal Microphone:** The built-in AMD ACP DMIC (`1022:15e2`) has no macOS driver. Use a 3.5 mm headset, USB mic, or Bluetooth headset.
7. **No CPU Temp / Fan RPM Telemetry:** `SMCAMDProcessor` / `AMDRyzenCPUPowerManagement` do not support Rembrandt (Family 19h Model 44h) and are intentionally excluded.
8. **No CUDA on macOS:** NVIDIA CUDA is unavailable on modern macOS; macOS creative apps use Metal. Dual-boot Windows 11 for CUDA workloads.
9. **Fan Spin at Boot:** Fans briefly spin up on boot because ASUS EC thermal profiles are not controlled by macOS without ASUS WMI/Armoury Crate.

## Kexts & Drivers in This EFI

**Kexts:**
`Lilu`, `RembrandtGPU` (custom Darwin 24 build), `VirtualSMC`, `SMCBatteryManager`, `ECEnabler`, `RestrictEvents`, `ForgedInvariant`, `NVMeFix`, `AppleALC`, `RealtekRTL8111`, `IOSkywalkFamily`, `IO80211FamilyLegacy`, `AMFIPass`, `AirPort_RTW89` (+ `AirPortRTW89Front`), `BlueToolFixup`, `BTSmpFixup`, `VoodooPS2Controller` (+ `VoodooPS2Keyboard`), `VoodooI2C` (+ `VoodooGPIO`, `VoodooI2CServices`, `VoodooInput`), `VoodooI2CHID`, `USBToolBox`, `UTBMap`, `XhciNudge`.

**Drivers:**
`OpenRuntime.efi`, `OpenHfsPlus.efi`, `ResetNvramEntry.efi`, `OpenCanopy.efi`.

## Credits

- [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, VirtualSMC, AppleALC, NVMeFix, RestrictEvents, BrcmPatchRAM (`BlueToolFixup`), VoodooPS2, OcBinaryData
- [AMD-OSX](https://github.com/AMD-OSX/AMD_Vanilla) — AMD Vanilla kernel patches
- [FranciumOS-org/Radeonized](https://github.com/FranciumOS-org/Radeonized) & [vlxlxlv/Radeonized](https://github.com/vlxlxlv/Radeonized) — AMD RDNA 2 (Rembrandt 680M) macOS GPU driver & Darwin 24 `glcave` offsets
- [NullMoth](https://github.com/nullmoth/nvidia-macos-driver) — Experimental NVIDIA Metal driver for macOS
- [MonkaKokosowa/XhciNudge](https://github.com/MonkaKokosowa/XhciNudge) — AMD Rembrandt XHCI single-MSI interrupt fix
- [AirPort_RTW89](https://github.com/al3xtjames) / Realtek RTW89 macOS Wi-Fi contributors
- [BTSmpFixup](https://github.com/acidanthera/BrcmPatchRAM) & Bluetooth SMP fixup contributors
- [USBToolBox](https://github.com/USBToolBox/kext) — USB port mapping
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) — I2C HID touchpad support
- [1Revenger1/ECEnabler](https://github.com/1Revenger1/ECEnabler) — Battery EC reading
- [ChefKissInc/ForgedInvariant](https://github.com/ChefKissInc/ForgedInvariant) — AMD TSC sync
- [Mieze/RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X) — Realtek RTL8111 Ethernet
- [dhinakg/AMFIPass](https://github.com/dhinakg) — AMFI bypass helper
- [idabgsram/ga401qm-opencore-efi](https://github.com/idabgsram/ga401qm-opencore-efi) — Repository layout & documentation inspiration

## Disclaimer

Use at your own risk. Always keep a working backup EFI on a USB drive before modifying your system ESP. Each bundled project retains its own license.
