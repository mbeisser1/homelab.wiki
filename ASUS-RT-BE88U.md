# Product
Asus [product page](https://www.asus.com/us/networking-iot-servers/wifi-routers/asus-gaming-routers/rt-be88u/).

Internet is only 1G up/down, but there might be advantages for NFS and SAMBA if not mounting in VMs.

# Network Ports

| Port Type | Speed | Quantity | Function |
|-----------|-------|----------|----------|
| Multi-Gigabit | 10G | 1 | WAN/LAN (Switchable) |
| Multi-Gigabit | 2.5G | 1 | WAN/LAN (Switchable) |
| SFP+ | 10G | 1 | SFP+ (Transceiver) |
| Gigabit | 2.5G | 4 | LAN |
| Gigabit | 1G | 4 | LAN |

**Total: 11 ports** (10 RJ45 + 1 SFP+)

Power Consumption: ??

## Merlin Firmware
Latest Stable: [3006.102.5](https://www.asuswrt-merlin.net/)
Date: 2025-10-04

This didn't have any features I needed and breaks the easy NordVPN VPN setup.

# Config Options

## Network
**Main Network**
- WIFI7 Mode - No
- MLO Frounthaul - No
 
**Guest Network Pro**
- Make a new guest network so the VLAN will work correctly, i.e. the main network can talk to devices on the guest network but not vice versa.
- Access Intranet - No
- Set AP Isolated - Yes

## LAN
- Setup dhcp range
- Set DNS (should we do this here or at WAN level?)
  - 9.9.9.9 (quad nine)
  - 1.1.1.1 (cloud flare)

| Client Name | MAC Address | IP Address | DNS Server | Host Name |
|-------------|-------------|------------|------------|-----------|
| NAS Workstation | ZZ:66:DE:4F:69:F4 | 192.168.50.100 | Default | - |
| Windows 11 VM | <get from VM> | 192.168.50.110 | Default | - |
| NAS Hosted | <get from VM> | 192.168.50.120 | Default | - |
| Brother Printer HL-2280DW | 00:80:92:CB:6B:AE | 192.168.50.200 | Default | brother |

