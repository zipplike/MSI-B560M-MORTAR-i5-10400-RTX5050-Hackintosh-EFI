# Hackintosh EFI — MSI MAG B560M MORTAR WIFI + i5-10400 + RTX 5050

OpenCore EFI shared for reference. Built with 1401 / NullMoth, tested working.

## Hardware
- CPU: Intel Core i5-10400 (Comet Lake), UHD Graphics 630 (headless)
- Motherboard: MSI MAG B560M MORTAR WIFI (MS-7D17)
- GPU: NVIDIA GeForce RTX 5050 8GB (NullMoth driver, Metal 3, 1920x1080 @165Hz)
- RAM: 16GB
- Storage: KINGSTON SA400 240GB SATA SSD (macOS), KINGSTON SKC2500M8 500GB NVMe (Windows)
- WiFi/Bluetooth: Intel Wi-Fi 6E AX210 (itlwm + HeliPort, no AirDrop/Handoff)
- Ethernet: Realtek Gaming 2.5GbE
- Audio: Realtek ALC897, alcid=13
- Monitor: TITAN ARMY P24A2G 1080p 165Hz, DP from RTX 5050

## macOS
- macOS Sequoia 15.8.5, SMBIOS iMac20,1
- Do NOT upgrade to Tahoe (RTX 5050 driver unsupported)
- SIP lowered by 1401 (unsigned NullMoth driver)

## BIOS
- Secure Boot: Disabled, CSM: Disabled / UEFI, Above 4G: Enabled
- Re-Size BAR: Enabled, DVMT: 64MB, IGD Multi-Monitor: Enabled
- First GPU: PEG, Fast Boot: Disabled, XHCI Hand-off: Enabled

## Before use
- Generate your own SMBIOS serials (SystemSerialNumber / MLB / SystemUUID / ROM are blanked)
- Fill your own WiFi SSID/password in itlwm.kext Info.plist (blanked)
- USB port mapping not done yet
- Sleep untested
- OpenCore theme: Acidanthera Syrah

## Disclaimer
For reference only, use at your own risk. Hackintosh is not supported by Apple.
