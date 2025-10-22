# Mount SnapRAID Pool
Use virtiofs for simplicity. (Could use 9p/Plan 9 but more complicated.)
- The guest root can modify files on the shared pool. 
- UID/GID mapping passes through transparently. Permissions on `/pool` will be the same in the guest as on the host.
- Other VMs can also access the same `/pool` from the host. Concurrent access is safe for SnapRAID,

## Host Machine Setup (Ubuntu)

1. Install required packages:
   ```bash
   sudo apt update
   sudo apt install qemu-guest-agent libvirt-daemon-system virtiofsd
   ```

2. Create socket directory with proper permissions:
   ```bash
   sudo mkdir -p /var/run/virtiofsd
   sudo chown root:libvirt-qemu /var/run/virtiofsd
   sudo chmod 770 /var/run/virtiofsd
   ```

3. Edit VM configuration:
   ```bash
   virsh edit nas-hosted
   ```

4. Enable shared memory
    ```xml
    <memory unit='KiB'>33554432</memory>
    <currentMemory unit='KiB'>33554432</currentMemory>
 
    <memoryBacking>
      <source type='memfd'/>
      <access mode='shared'/> <!-- here! -->
    </memoryBacking>
    ``` 

5. Add to `<devices>` section:
   ```xml
    <filesystem type='mount' accessmode='passthrough'>
      <driver type='virtiofs'/>
      <source dir='/pool'/>
      <target dir='shared_pool'/>
      <address type='pci' domain='0x0000' bus='0x07' slot='0x00' function='0x0'/>
    </filesystem>
   ```

## Guest VM Setup

1. Install required packages:
   ```bash
   sudo apt update
   sudo apt install qemu-guest-agent
   ```

2. Create mount point:
   ```bash
   sudo mkdir -p /pool
   ```

3. Mount the shared directory:
   ```bash
   sudo mount -t virtiofs shared_pool /pool
   ```

4. Add to `/etc/fstab`:
   ```
   shared_pool /mnt/pool virtiofs rw,relatime 0 0
   ```

## Restart Services

1. On host, restart libvirt service:
   ```bash
   sudo systemctl restart libvirtd
   ```

2. On VM, restart the guest services:
   ```bash
   sudo systemctl restart qemu-guest-agent
   ```