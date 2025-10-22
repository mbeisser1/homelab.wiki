# System Setup

I wanted a single workstation that could:
- daily driver
  - software development including unreal 5 
- gaming machine
- NAS
- run hosted services (expose via vps)

# Existing Setup

## NAS (2015 Build)
| Component | Model / Details | Notes | Price (US Dollars) |
|------------|-----------------|--------|
| **Case** | [U-NAS NSC-810A](https://www.u-nas.com/xcart/cart.php?target=product&product_id=17640)| Mini-ITX, 8-bay NAS chassis | 220 |
| **Motherboard** | [Supermicro X10SLL-F](https://www.supermicro.com/en/products/motherboard/X10SLL-F) | Mini-ITX, IPMI remote management, only basic fan control in bios, doesn't expose sensors to lmsensors | 215 |
| **CPU** | [Intel Xeon E3-1230 v3](https://www.intel.com/content/www/us/en/products/sku/75054/intel-xeon-processor-e31230-v3-8m-cache-3-30-ghz/specifications.html) | 4C/8T, no integrated GPU | 265 |
| **RAM** | 2×16 GB DDR3-1600 ECC UDIMM | 32 GB total ECC memory | 300 |
| **Storage** | 6×20 TB SATA HDD (various) | snapraid + mergerfs | |
| **GPU** | None | Headless, IPMI used for management | |
| **PSU** | [SeaSonic SS-350M1U 350 W] (https://www.newegg.com/seasonic-usa-ss-350m1u-atx12v-eps12v-350-w-80-plus-gold-certified-power-supply/p/N82E16817151116?Item=N82E16817151116&PID=4897915) | 1U form factor| 120 |

The machine was a great introduction to data hoarding and self‑hosting. However, the system had no iGPU for Jellyfin transcoding, no space for a dedicated graphics card, some cooling issues, and then the power supply died. 

## Gaming PC (2016)
Case:  Corsair CC-9011049-WW Obsidian Series Black 450D
Mobo: Asus Z170-A ATX DDR4 Motherboards 
CPU: Intel Core i7 6700K 4.00 GHz Quad Core Skylake, Socket LGA 1151 [BX80662I76700K] 
RAM :G.SKILL RipjawsV Series DDR4 RAM (XMP) 32GB (2x16GB) 2400MT/s
GFX: RTX 3090 Founders Edition
Power: CORSAIR HX Series, HX1200, 1200 Watt, 80+ Platinum Certified, Fully Modular Power Supply


# New Setup

## Hardware

Hardware:

    Ubuntu host OS (native Linux)
    Intel Arc A310 - host display + Jellyfin transcoding
    RTX 3090 - PRIME offload for Unreal Engine on host, passthrough to Windows VM when gaming
    Windows 11 VM - gaming with RTX 3090 passthrough, accessed via Looking Glass + SPICE + Scream
    Linux VM - self-hosted services (Nextcloud, XWiki, etc.) without GPU
