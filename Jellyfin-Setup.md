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
- 


| PCI IDs | Name | Architecture | Codename | Kernel | EU Number |
|---------|------|--------------|----------|--------|-----------|
| 56A6 | Intel Arc A310 Graphics | Xe-HPG | Alchemist | 6.2 | 96 |


# Docker
Dockher Hub Images: https://hub.docker.com/r/jellyfin/jellyfin/
Docker Compose: https://github.com/mbeisser1/homelab/tree/main/nas/docker/jellyfin

We don't want to run as root

Make docker volume directories (so we're sure on the permissions).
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
