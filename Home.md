# Overview

I wanted a single workstation that could:
- daily driver
  - software development including unreal 5 
- gaming machine
- NAS
- run hosted services (expose via vps)

# Desired System Setup

- Ubuntu Host OS (native Linux)
   - Dev
     - Unreal 5 - offload to RTX 3090 (no windows VM)
   - Docker
     - Jellyfin
       - Use Arc A310 for transcoding
       - Connect externally via tailscale
   - VMs
     - Hosted Services (Ubuntu 24.04)
       - Connected to Hetzner vps via Wireguard
       - Docker
         - XWiki
         - Nextcloud
         - Joplin
         - OnlyOffice
         - Cockpit
         - Wireguard
     - Gaming (Windows 11)
       - RTX 3090 pass through, accessed via Looking Glass + SPICE + Scream?
       - Office
- Hetzner VPS
  - Hosts bitrealm.dev
  - Reverse proxy for hosted services

## Hardware


# Previous Setup
I had 2 old machines; A NAS and a gaming PC. The power supply on the NAS died, and the only way to turn the PC on was to get down and press the power button conveniently hidden below the graphics card on the motherboard.

## NAS (2015)
| Component | Model / Details | Notes | Price $ (USD) |
|-----------|-----------------|-------|--------------------|
| **Case** | [U-NAS NSC-810A](https://www.u-nas.com/xcart/cart.php?target=product&product_id=17640)| Mini-ITX, 8-bay NAS chassis | 220 |
| **PSU** | [SeaSonic SS-350M1U 350 W](https://www.newegg.com/seasonic-usa-ss-350m1u-atx12v-eps12v-350-w-80-plus-gold-certified-power-supply/p/N82E16817151116?Item=N82E16817151116&PID=4897915) | 1U form factor| 65 |
| **Motherboard** | [Supermicro X10SLL-F](https://www.supermicro.com/en/products/motherboard/X10SLL-F) | Mini-ITX, IPMI remote management, basic fan control in bios, no sensors in lmsensors | 215 |
| **CPU** | [Intel Xeon E3-1230 v3](https://www.intel.com/content/www/us/en/products/sku/75054/intel-xeon-processor-e31230-v3-8m-cache-3-30-ghz/specifications.html) | 4C/8T, no integrated GPU | 265 |
| **CPU Cooler** | [Noctua NH-L9i, Low-Profile](https://www.newegg.com/noctua-nh-l9i/p/N82E16835608029?Item=N82E16835608029) | | 50  |
| **Exhaust Fans** | 2x [Noctua NF-F12 PWM, 4-Pin ](https://www.newegg.com/noctua-nf-f12-pwm-case-fan/p/N82E16835608026?Item=N82E16835608026) | | 40 |
| **RAM** | 4×8 GB DDR3-1600 ECC UDIMM | 32 GB total ECC memory | 225 |
| **Storage** | 6×20 TB SATA HDD (various) | snapraid + mergerfs | |
| **GPU** | None |  |  |
| **Total (without drives)** |  |  | 1,080  |

The machine was a great introduction to data hoarding and self‑hosting. However, the system had no iGPU for Jellyfin transcoding, no space for a dedicated graphics card, some cooling issues, and then the power supply died. 

### Hard Drives
Recently replaced all drives.

|Label     |Size (TB) |Make            |Model        |ID                    |Date Purchased |Cost (USD) |
| -------- |:--------:|:--------------:|:-----------:|:--------------------:|:-------------:|:---------:|
|**VOL1**  |20        |Seagate         |IronWolf Pro |ST20000NE000‑3G5101   |2025‑01‑31     |290        |
|**VOL2**  |20        |Western Digital |Red          |WDC WD201KFGX‑68BKJN0 |2022‑11‑28     |341        |
|**VOL3**  |20        |Western Digital |Red          |WDC WD201KFGX‑68BKJN0 |2022‑11‑28     |341        |
|**PAR1**  |20        |Seagate         |Exos X20     |ST20000NM007D‑3DJ103  |2025‑08‑22     |240        |
|**VOL4**  |20        |MDD             |NAS          |—                     |2025‑10‑15     |290        |
|**Dead**  |20        |Seagate         |Exos X20     |ST20000NM007D‑3DJ103  |2025‑08‑22     |240        |
|**PAR2**  |20        |Seagate         |IronWolf Pro |ST20000NE000‑3G5101   |2025‑01‑31     |290        |
|**Total** |          |                |             |                      |               |**2,032**  |

## Gaming PC (2016)
| Component | Model / Details | Notes | Cost (USD) |
|------------|-----------------|--------|-------------|
| **Case** | [Corsair Obsidian Series 450D (CC‑9011049‑WW)](https://www.corsair.com/us/en/p/pc-cases/cc-9011049-ww/obsidian-series-450d-mid-tower-pc-case-cc-9011049-ww) | Mid‑tower ATX | 116 |
| **Motherboard** | [ASUS Z170-A](https://www.amazon.com/dp/B012NH05UW)  | ATX, DDR4 | 155 |
| **CPU** | [Intel Core i7‑6700K](https://www.amazon.com/dp/B012M8LXQW) | 4 cores / 8 threads, 4.0 GHz base (4.2 GHz boost), LGA 1151 | 340 |
| **CPU Cooler** | [Cooler Master Hyper 212 EVO (RR-212E-20PK-R2)](https://www.amazon.com/dp/B005O65JXI) |  | 30 |
| **RAM** | [G.SKILL Ripjaws V Series DDR4 RAM (F4-2400C15D-32GVR)](https://www.amazon.com/dp/B018OB5RB8) | (2x16GB) 32GB 2400MT/s  | 130 |
| **GPU** | NVIDIA GeForce RTX 3090 | Founders Edition 24GB GDDR6   | 900 |
| **GPU Cables | (12P to 2x 8P PCIe Adapter)[https://www.amazon.com/dp/B08Z5QYMFR] | 300cm | 20 |
| **PSU** | [CORSAIR HX1000](https://www.amazon.com/dp/B07RX2DRXQ) | 1000 W, 80+ Platinum, fully modular | 170 |
| **Wifi** | [ASUS Wi-Fi PCI Express Adapter (PCE-AC56)](https://www.amazon.com/dp/B00JNA337K) | | 63 |
| **HDD** | [WD Blue 4TB - 5400 RPM SATA (WD40EZRZ)](https://www.amazon.com/dp/B013HNYV8I) | | 125 |
| **Blu-Ray** | [LG WH16NS40 SATA 16x Blu-ray Disc Rewriter](https://www.amazon.com/dp/B00E7B08MS) | | 60  |
| **Total** |  |  | 2109 |

