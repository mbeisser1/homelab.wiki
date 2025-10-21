# User and Groups
Check [user setup](user-setup).

Ensure the user primary group as `hosted` to match the mergerfs pool permissions. (Samba shares `/pool` as well!)
```sh
id mbeisser
uid=1000(mbeisser) gid=20250(hosted) groups=20250(hosted),123(docker)
```

The render group allows unprivileged access to GPU devices. We'll add to the Jellyfin container
```sh
getent group render | cut -d: -f3
```

# GPU
Intel Arc A310
- [Intel supported gpus](https://dgpu-docs.intel.com/devices/hardware-table.html#gpus-with-supported-drivers)
- [Intel Linux Driver instructions](https://dgpu-docs.intel.com/driver/client/overview.html)

An HWE kernel is not required.
| PCI IDs | Name | Architecture | Codename | Kernel | EU Number |
|---------|------|--------------|----------|--------|-----------|
| 56A6 | Intel Arc A310 Graphics | Xe-HPG | Alchemist | 6.2 | 96 |

Install the drivers
```sh
sudo apt-get update
sudo apt-get install -y software-properties-common

# Add the intel-graphics PPA
sudo add-apt-repository -y ppa:kobuk-team/intel-graphics

# Install the compute-related packages
sudo apt-get install -y libze-intel-gpu1 libze1 intel-metrics-discovery intel-opencl-icd clinfo intel-gsc

# Install the media-related packages.
sudo apt-get install -y intel-media-va-driver-non-free libmfx-gen1 libvpl2 libvpl-tools libva-glx2 va-driver-all vainfo

# For pytorch (optional)
sudo apt-get install -y libze-dev intel-ocloc

# hardware ray tracing support
sudo apt-get install -y libze-intel-gpu-raytracing
```
Verify drivers:
```sh
clinfo | grep "Device Name"
```
Check GPU usage:
```sj
sudo intel_gpu_top
```

# Docker
Dockher Hub Images: https://hub.docker.com/r/jellyfin/jellyfin/
Docker Compose: https://github.com/mbeisser1/homelab/tree/main/nas/docker/jellyfin

We don't want to run as root. That screws up our permissions.

Make docker volume directories.
```sh
mkdir -p ~/hosted/docker/jellyfin/{config,cache}
```

Find the correct device
```sh
ls -la /dev/dri/by-path/
lshw -C display
```
Be sure to list the `renderer` and `card`

Jellyfin access: 
```
http://nas-dev:8096 
```
