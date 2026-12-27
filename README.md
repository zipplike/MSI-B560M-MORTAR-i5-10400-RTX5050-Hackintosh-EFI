# 黑苹果 EFI 分享：微星 B560M 迫击炮 + i5-10400 + RTX 5050

这是我自己电脑上实测能用的 OpenCore EFI，分享给同配置的朋友参考，少走弯路。

## 一句话总结
除了 WiFi 需要用 HeliPort 连接、没有隔空投送 AirDrop 以外，其他功能全部正常。最重要的是：**RTX 5050 显卡可以驱动**，165Hz 高刷、声音、蓝牙、有线网都正常。

## 我的电脑配置
- CPU：Intel i5-10400
- 主板：微星 MAG B560M MORTAR WIFI（迫击炮）
- 显卡：NVIDIA RTX 5050 8GB
- 内存：16GB
- 硬盘：金士顿 SA400 240GB 固态装 macOS，另一块 NVMe 装 Windows 双系统
- 网卡：Intel AX210（WiFi + 蓝牙）
- 声卡：Realtek ALC897
- 显示器：1080p 165Hz，DP 线插显卡

## 能用什么
- ✅ RTX 5050 驱动，165Hz
- ✅ 声音、蓝牙、有线网络
- ✅ WiFi（用 HeliPort 软件连接，不是原生 WiFi 图标）
- ✅ 双系统开机选 Windows / macOS
- ❌ 隔空投送 AirDrop、接力没有（AX210 网卡限制）
- ⚠️ 睡眠没测，我习惯关机
- ⚠️ USB 端口映射还没做，日常口够用

## 系统版本
macOS Sequoia 15.8.5。**不要升级到 Tahoe**，5050 驱动不支持。

## 使用前注意
1. 先生成你自己的序列号三码（我已清空），不要直接用别人的
2. WiFi 账号密码我已清空，自己填 itlwm 里的
3. BIOS：关 Secure Boot、关 CSM、开 Above 4G、开 Re-Size BAR、DVMT 64MB
4. EFI 下载在 Releases 里，解压后 BOOT + OC 两个文件夹放进 EFI 分区

## 说明
用 1401 / NullMoth 方案制作，第三方显卡驱动，SIP 已降低。仅供参考，风险自担，重要文件别只放 macOS 里。

---

# English Version

# Hackintosh EFI: MSI B560M MORTAR + i5-10400 + RTX 5050

Tested working OpenCore EFI from my own PC, shared for reference.

Except WiFi via HeliPort and no AirDrop, everything works. **RTX 5050 is driven**, 165Hz, audio, Bluetooth and Ethernet all work.

## Hardware
- CPU: Intel i5-10400
- Motherboard: MSI MAG B560M MORTAR WIFI
- GPU: NVIDIA RTX 5050 8GB
- RAM: 16GB
- Storage: Kingston SA400 240GB SSD for macOS, NVMe for Windows dual boot
- WiFi/Bluetooth: Intel AX210
- Audio: Realtek ALC897
- Monitor: 1080p 165Hz via DP

## Works
- RTX 5050 driver, 165Hz
- Audio, Bluetooth, Ethernet
- WiFi via HeliPort
- Dual boot Windows / macOS
- No AirDrop / Handoff
- Sleep untested, USB mapping not done

## macOS
Sequoia 15.8.5. Do NOT upgrade to Tahoe, RTX 5050 driver unsupported.

## Before use
Generate your own SMBIOS serials (blanked), fill your own WiFi (blanked). BIOS: Secure Boot off, CSM off, Above 4G on, Re-Size BAR on, DVMT 64MB. EFI zip in Releases, put BOOT + OC into EFI partition.

Built with 1401 / NullMoth, SIP lowered. Reference only, use at your own risk.
