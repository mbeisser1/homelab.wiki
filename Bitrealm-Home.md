# System Setup

I wanted a single workstation that could:
- daily driver
  - software development including unreal 5 
- gaming machine
- NAS
- run hosted services (expose via vps)

# Existing Setup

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
| **Case** | [Corsair Obsidian Series 450D (CC‑9011049‑WW)](https://www.corsair.com/us/en/p/pc-cases/cc-9011049-ww/obsidian-series-450d-mid-tower-pc-case-cc-9011049-ww) | Mid‑tower ATX | — |
| **Motherboard** | ASUS Z170‑A | ATX, DDR4 support, solid overclocking features | — |
| **CPU** | Intel Core i7‑6700K | 4 cores / 8 threads, 4.0 GHz base (4.2 GHz boost), LGA 1151 | — |
| **RAM** | G.SKILL Ripjaws V DDR4‑2400 (2 × 16 GB, 32 GB total) | XMP profile support | — |
| **GPU** | NVIDIA RTX 3090 Founders Edition | High‑end GPU, excellent for compute/rendering workloads | — |
| **PSU** | Corsair HX1200 | 1200 W, 80+ Platinum, fully modular | — |
| **Total** |  |  | — |


# New Setup

## Hardware

Hardware:

    Ubuntu host OS (native Linux)
    Intel Arc A310 - host display + Jellyfin transcoding
    RTX 3090 - PRIME offload for Unreal Engine on host, passthrough to Windows VM when gaming
    Windows 11 VM - gaming with RTX 3090 passthrough, accessed via Looking Glass + SPICE + Scream
    Linux VM - self-hosted services (Nextcloud, XWiki, etc.) without GPU
