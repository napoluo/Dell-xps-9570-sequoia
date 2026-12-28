# Changelog

## 2026-12-25 仓库建立
- 公开脱敏版：两份 config 的 SMBIOS 三码与 ROM 全部清空，须自行生成。
- 仓库仅含文本文件（config / README / 清单）；完整二进制 EFI 走 Release 或按 MANIFEST.md 上游组装。

## 2026-12-09 回退 itlwm + HeliPort
- AirportItlwm 2.4.0-alpha 卡苹果标志无法进系统，config 改回 itlwm 启用、AirportItlwm 禁用。原生 WiFi 路线暂缓。

## 2026-11-26 蓝牙驱动更新
- IntelBluetoothFirmware / IntelBTPatcher 换社区版 2.5.2，BlueToolFixup 2.7.2，boot-args 加 `-btlfxallowanyaddr`。

## 2026-11-22
- boot-args 去掉 `-v`；选择器超时改 10 秒；HideAuxiliary 开启，只显示 macOS / Windows。

## 2026-11-17 首版
- OpenCore 1.0.8，macOS Sequoia 15.8.3，4K 主配置 + 1080p 备用，图形化选择器（OcBinaryData）。
- SecureBootModel=Disabled、JumpstartHotPlug=True、APFS MinDate/MinVersion=-1 修复安装第二阶段无限重启。
