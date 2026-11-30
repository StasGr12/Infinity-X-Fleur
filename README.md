# Infinity X Fleur Releases

**Before you install the ROM**

**Please NOTE that I am new in custom rom development and might not provide excellent support for the ROM**

**If you encounter any issue please open github issue!**

## Features
- FleuxSU
- SUSFS 2.3.0
- Viper4FX RE
- MIUI Camera
- VoLTE Support
- Online OTA

## Device Sources
### Project Infinity X v3.X
| Type  | Source | Branch |
|----|----|----|
| Device | [StasGr12/android_device_xiaomi_fleur​](https://github.com/StasGr12/android_device_xiaomi_fleur​) | Infinity-16 |
| Vendor | [z3rh0/proprietary_vendor_xiaomi_fleur](https://github.com/z3rh0/proprietary_vendor_xiaomi_fleur) | lineage-23.2 |
| Kernel | [StasGr12/android_kernel_xiaomi_mt6781](https://github.com/StasGr12/android_kernel_xiaomi_mt6781) | lineage-23.2-ksun-susfs |

### Project Infinity X v4.X
| Type  | Source | Branch |
|----|----|----|
| Device | [StasGr12/android_device_xiaomi_fleur​](https://github.com/StasGr12/android_device_xiaomi_fleur​) | Infinity-17 |
| Vendor | [Afifmomin/vendor_xiaomi_fleur​](Afifmomin/vendor_xiaomi_fleur​) | lineage-24.0 |
| Kernel | [Daliboss/fleux​](https://gitlab.com/Daliboss/fleux​) | lineage-24.0 |


# Instructions:
## Flashing Instuctions
Before installing please remember that:

> [!WARNING]
> **YOU are choosing to make these modifications and**
> **I am not responsible for bricked devices or dead SD cards**

> [!NOTE]
> You can't use this rom with any other recovery than the one provided with the rom

### Prequirements:
- Unlocked Bootloader
### MANUAL METHOD:
 1. Download and install:
   - [ADB & FASTBOOT](https://developer.android.com/tools/releases/platform-tools?hl=en)
   - [Google USB Drivers](https://developer.android.com/studio/run/win-usb?hl=en)
 2. Reboot the PC
 3. Download the ROM ZIP and boot.img from [releases](https://github.com/StasGr12/Infinity-X-Fleur/releases) and move them to the directory with ADB & FASTBOOT
 4. Flash the boot.img and reboot to recovery:
    - Enter the directory with ADB & FASTBOOT from CMD using cd command
    - Hold power button and volume down until the screen shows FASTBOOT
    - Plug your phone to your PC via USB and run fastboot devices in the CMD
      - If it shows a device your good to go
    - Flash the boot.img
      - Run this command in CMD:
          ```bash
          fastboot flash --slot=all boot boot.img
          ```
    - Reboot to recovery
      - Run this command in CMD:
      - fastboot reboot recovery
 5. Install the ROM
    - When in recovery press the Factory Reset button then press format data twice
    - Press apply update button and Apply from ADB
    - Run this command in CMD:
      ```bash
      adb sideload "ROM NAME".zip
      ```
    - Make sure that you replace "ROM NAME" with the real name of ROM zip file
    - Press the reboot to system button
 6. Enjoy!
### FLASH IN BROWSER METHOD:
 1. Open [My OpenFlash Fork](https://stasgr12.github.io/openflash/) (Thanks [@bobaka10](https://github.com/bobaka10/) for the orginal project) in WebUSB supported web browser (For example: Google Chrome, Microsoft Edge).
 2. Follow the instructions on page.
 3. Enjoy!

## Activating Viper4FX
 1. Open ViperFX app
 2. Go to settings and enable Legacy mode
 3. Go back to the main screen of the app and enable the ViperFX
 4. Enjoy!

## Passing Play Integrity
### NEW METHOD ( INFINITY X 3.11 & UP )
 Watch this tutorial:
 [![Play Integrity Fix(NEW)](https://img.youtube.com/vi/m9mnRC1F6B8/0.jpg)](https://www.youtube.com/watch?v=m9mnRC1F6B8)
### LEGACY METHOD ( INFINITY X 3.10 & GPAY USERS)
 1. Download and install:
    - For Project Infinity X v3.x [Kernel SU Next Manager](https://github.com/KernelSU-Next/KernelSU-Next/releases)
    - For Project Infinity X v4.0 [BakaSU Menager](https://github.com/Baka-SU/BakaSU/releases)
    - For Project Infinity X v4.1 [FleuxSU Menager](https://gitlab.com/daliboss/fleux-app/-/releases)
 3. Disable conflicting fixes:
    - Open settings
    - For Infinity X 3.10: Go to Infinity Suite -> Miscellaneous -> Spoofing
    - For Infinity X 3.11 & UP: Go to Infinity Suite -> Miscellaneous -> Spoofing -> Play Integrity Fix
    - Disable Play Integrity Fix
 4. Download these modules:
    - [Zygisk Next](https://github.com/LSPosed/ZygiskNext/releases)
    - [TEESimulator](https://github.com/JingMatrix/TEESimulator/releases)
    - [Integrity Box](https://github.com/MeowDump/Integrity-Box/releases)
 5. Install modules you just downloaded:
    - Open KernelSU NEXT Manager.
    - Go to the Modules tab.
    - Tap +, select the ZIPs, and install.
    - Reboot your device!
 6. Configuration of the Integrity Box module
    - Open Kernel SU NEXT Menager
    - Go to modules
    - Enter WEB UI
    - Press Set Profile button under Miscellaneous section
    - Select Supreme Profile
    - Exit the WEB UI
 7. Press the action button
 8. Enjoy!

## GPAY Fix
 1. Use [LEGACY](https://github.com/StasGr12/Infinity-X-Fleur/tree/main#legacy-method--infinity-x-310--gpay-users) method to Fix Play Integrity
 2. Install Google Wallet App
 3. Add Google Wallet to Targets:
    - Open WEBUI of Integrity Box
    - Go to: Toolkit -> Manage Targets
    - Click slider next to Google Wallet App
 4. Press the action button
 5. Enjoy!

## VoLTE Fix ( Project Infinity X v4.0 and UP )
1. Check your carrier ID
```bash
adb shell dumpsys isub | grep -o 'carrierId=[0-9]*' | head -1
```
2. Clone this repo
```bash
https://github.com/AlomX/LineageOS-23-Redmi-Note-11S-fleur-VoLTE-Fix
```
3. Inside the folder run 
```bash
adb pull /system_ext/priv-app/CarrierConfig/CarrierConfig.apk tools/
```

4. Go inside tools/ folder
```bash
cd tools
```
5. Build carrierconfig
```bash
python build_carrierconfig.py --carrier-id {carrier_id_without_braces}
```

6. Build flashable module
```bash
python build_cc_module.py
```

7. Copy the module from tools/ folder to your phone

8. Flash the module in your root menager( For example: BakaSU, Magisk ) alongside meta module (For example: [meta magic mount rs](https://github.com/Tools-cx-app/meta-magic_mount-rs), [mountify](https://github.com/backslashxx/mountify)(RECOMMENDED))

9. Reboot your phone and check if VoLTE is available in sim settings.

10. Enjoy!

## Device specifications

|                   Basic | Spec Sheet                                                         |
| ----------------------: | :----------------------------------------------------------------- |
|                     SoC | MediaTek® Helio G96 (MT6781)                                       |
|                     CPU | Octa-core CPU with 2x Cortex-A76 & 6x Cortex-A55                   |
|                     GPU | Mali-G57 MC2                                                       |
|                  Memory | 6/8 RAM (LPDDR4X)                                                  |
| Shipped Android Version | 11 with MIUI 13                                                    |
|                 Storage | 64/128/256 (UFS 2.2)                                               |
|                 Battery | 5000 mAh, non-removable                                            |
|                 Display | 1080 x 2400 pixels, 20:9 ratio, 6.43 inches, 60/90 Hz, AMOLED      |
|                  Camera | 108MP/64MP (Primary), 8MP (Ultra-wide), 2MP (Macro)                |

![Redmi Note 11S](https://i01.appmifile.com/v1/MI_18455B3E4DA706226CF7535A58E875F0267/pms_1678377190.61589211!800x800!85.png)
