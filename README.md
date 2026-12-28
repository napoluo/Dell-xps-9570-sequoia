# Dell XPS 9570 Sequoia

Dell XPS 15 9570 黑苹果 OpenCore EFI，macOS Sequoia 15.8.3。仓库名 `dell-xps-9570-sequoia`。

> ⚠️ **使用前必读**：本仓库 config 里的 SMBIOS 三码（SystemSerialNumber / MLB / SystemUUID / ROM）已全部清空。**必须用 GenSMBIOS / macserial 为 MacBookPro15,1 生成你自己的三码**再填入 `PlatformInfo → Generic`，不要用别人的序列号登录 iCloud / iMessage。

## 硬件 / Specs

| 项目 | 配置 |
|---|---|
| 机型 | Dell XPS 15 9570 |
| CPU | Intel i7-8750H |
| 核显 | Intel UHD 630 |
| 独显 | GTX 1050 Ti（已屏蔽，macOS 不可用） |
| 无线 | Intel AX210（WiFi + 蓝牙），itlwm 2.3.0 + HeliPort |
| 屏幕 | 4K 显示屏（另附 1080p 备用 config） |
| 硬盘 | SSD（非三星，确切型号未记录 / not specified） |
| 内存 | 32GB |
| 声卡 | ALC298，layout-id 30（`alcid=30`） |
| 系统 | macOS Sequoia 15.8.3 |
| 引导 | OpenCore 1.0.8 |
| SMBIOS | MacBookPro15,1 |

`EFI/OC/config.plist` 为 4K 屏主配置，`config-1080p.plist` 为 1080p 备用配置。

## 能用 / 不能用

能用：核显加速、声卡、WiFi（itlwm + HeliPort，非原生菜单）、蓝牙（IntelBluetoothFirmware/IntelBTPatcher 社区版 2.5.2 + BlueToolFixup 2.7.2）、触控板/键盘、电池、亮度键、USB 端口映射、图形化启动选择器（10 秒超时，Ctrl+Enter 设默认系统）。

不能用：GTX 1050 Ti 独显、AirDrop/接力、SD 读卡器。

原生 WiFi（AirportItlwm）暂缓：2026-12 试过两版，一版 WiFi 打不开，一版卡苹果标志无法进系统，已回退 itlwm + HeliPort。config 里 AirportItlwm.kext 默认禁用，**两个 WiFi 驱动绝不能同时启用**。

Clover 不收录：实测 Clover 在此机无法启动 Sequoia（卡在 boot.efi 校验），只用 OpenCore。

## 仓库里有什么 / 没有什么

GitHub 连接器只能推送文本文件，二进制推不了，所以本仓库只放：

- `EFI/OC/config.plist`、`EFI/OC/config-1080p.plist`（已脱敏）
- 本 README、`CHANGELOG.md`、`MANIFEST.md`（kext/ACPI/驱动版本清单）

完整 EFI（含 kext、ACPI .aml、OpenCore.efi、OcBinaryData 图形资源，约 54MB zip）需从 Release 下载；若 Release 暂无附件，按 `MANIFEST.md` 的版本从各上游项目 Releases 自行下载组装，OcBinaryData 从 OpenCorePkg 仓库获取。

## 安装步骤

1. 下载完整 EFI，填入自己生成的三码（两份 config 都要填）。
2. 把 `EFI` 文件夹拷入 U 盘 ESP / 硬盘 ESP。
3. BIOS 关闭 Secure Boot，F12 选 OpenCore 启动。
4. 安装/进系统后安装 HeliPort 并加入登录项，WiFi 走 HeliPort 连接。
5. 在选择器里按 Ctrl+Enter 设定默认启动系统。

## English summary

OpenCore 1.0.8 EFI for Dell XPS 15 9570 (i7-8750H, UHD 630, Intel AX210 via itlwm + HeliPort, ALC298 layout 30, GTX 1050 Ti disabled) running macOS Sequoia 15.8.3 with MacBookPro15,1 SMBIOS. **SMBIOS serials are blanked — generate your own** with GenSMBIOS/macserial before use. Not working: dGPU, AirDrop, SD reader. Native AirportItlwm is paused after a boot hang; itlwm is the default. This repo holds the sanitized configs and docs only (binary EFI is distributed via Releases / upstream downloads listed in MANIFEST.md).

## 免责声明

Hackintosh 违反 Apple EULA 风险自担；刷机/改 EFI 前备份原 ESP，出问题用 U 盘 EFI 恢复。
