# MANIFEST — 组件版本清单

## Kexts（EFI/OC/Kexts）

| Kext | 版本 | 默认启用 |
|---|---|---|
| AirportItlwm.kext | 2.4.0 | 否（原生 WiFi 试验，勿与 itlwm 同开） |
| AppleALC.kext | 1.9.8 | 是 |
| BlueToolFixup.kext | 2.7.2 | 是 |
| BrightnessKeys.kext | 1.0.3 | 是 |
| CPUFriend.kext | 1.3.0 | 是 |
| CPUFriendDataProvider.kext | 1.0.0 | 是 |
| IntelBTPatcher.kext | 2.5.2 | 是 |
| IntelBluetoothFirmware.kext | 2.5.2 | 是 |
| Lilu.kext | 1.7.2 | 是 |
| NVMeFix.kext | 1.1.3 | 是 |
| SMCBatteryManager.kext | 1.3.8 | 是 |
| SMCDellSensors.kext | 1.3.8 | 是 |
| SMCProcessor.kext | 1.3.8 | 是 |
| USBPorts.kext | 2006 | 是 |
| VirtualSMC.kext | 1.3.8 | 是 |
| VoodooI2C.kext | 2.9.1 | 是 |
| VoodooI2CHID.kext | 1.0 | 是 |
| VoodooPS2Controller.kext | 2.3.7 | 是 |
| WhateverGreen.kext | 1.7.1 | 是 |
| itlwm.kext | 2.3.0 | 是 |

上游：acidanthera（Lilu/WhateverGreen/AppleALC/VirtualSMC/VoodooPS2/NVMeFix/BrightnessKeys/BrcmPatchRAM）、OpenIntelWireless（itlwm/IntelBluetoothFirmware/HeliPort）、VoodooI2C。CPUFriendDataProvider 与 USBPorts 为 XPS 9570 专用数据。

## ACPI（EFI/OC/ACPI）

SSDT-PLUG、SSDT-USBX、SSDT-PNLF、SSDT-DGPU、SSDT-PCI0、SSDT-I2CX、SSDT-PS2K、SSDT-TYPC（.aml 二进制，随完整 EFI 分发）。

## UEFI Drivers / Tools

OpenRuntime.efi、OpenHfsPlus.efi、OpenCanopy.efi；Tools: CleanNvram.efi、OpenShell.efi。OpenCore 1.0.8，图形资源 OcBinaryData 从 OpenCorePkg 获取。

## boot-args

`keepsyms=1 debug=0x100 alcid=30 -wegnoegpu darkwake=1 -btlfxallowanyaddr`
