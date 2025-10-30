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

Power Consumption: ~10 Watts

## Merlin Firmware
Latest Stable: [3006.102.5](https://www.asuswrt-merlin.net/)
Date: 2025-10-04

Download and install for `dnsmasq`.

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

| Client Name               | MAC Address       | IP Address     |
|---------------------------|-------------------|----------------|
| NAS Workstation (10G NIC) | 4E:66:DE:4F:69:F4 | 192.168.50.100 |
| Windows 11 VM             | VM assigned       | 192.168.50.110 |
| NAS Hosted                | VM assigned       | 192.168.50.120 |
| Brother Printer HL-2280DW | 00:80:92:CB:6B:AE | 192.168.50.200 |

## VPN
**VPN Fusion**
- Add NordVPN
  - Generate new token: Home > NordVPN > Access token
- Apply to all devices - No
  - Add devices as needed

## Administration
**System**
- Enable JFFS custom scripts and configs
  (This allows dnsmasq changes to survive reboots)

## dnsmasq

**SSH Steps:**

```bash
# Connect to router
ssh bitadmin@192.168.50.1

# Create dnsmasq config
vi /jffs/configs/dnsmasq.conf.add
address=/stream.bitrealm.dev/192.168.50.100
address=/stream.bitrealm.dev/::1 # disable ipv6 locally for this domain name

service restart_dnsmasq
```

- Use `/jffs/configs/dnsmasq.conf.add` (not `/etc/dnsmasq.conf` — changes won't survive reboot)
- Entries automatically merge with firmware's default configuration
- Changes persist across reboots and firmware updates