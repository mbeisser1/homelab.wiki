# Mount SnapRAID Pool
Use virtiofs for simplicity. (Could use 9p/Plan 9 but more complicated.)
- The guest root can modify files on the shared pool. 
- UID/GID mapping passes through transparently. Permissions on `/pool` will be the same in the guest as on the host.
- Other VMs can also access the same `/pool` from the host. Concurrent access is safe for SnapRAID

## Host System

### Install VirtioFS daemon
```bash
sudo apt-get install virtiofsd
sudo systemctl enable virtiofsd
sudo systemctl start virtiofsd
```

### Enabled shared memory
In virt-manager:
- Select the VM
- Click **Details**
- Navigate to **Memory**
- Check **Enable Shared Memory**
- Click **Apply**

### Add VirtioFS device to VM
- Open virt-manager
- Right-click your VM → **Details**
- Click **+ Add Hardware** (bottom left)
- Select **Filesystem**
- Configure as follows:
  - **Driver**: `VirtioFS`
  - **Source Path**: `/path/to/snapraid/pool` (the actual host path to your SnapRAID pool)
  - **Target Path**: `pool` (this becomes the mount tag)
  - Click **Finish**

## Guest VM Setup

### 2. Mount VirtioFS at /pool
```bash
sudo mkdir -p /pool
sudo mount -t virtiofs pool /pool
```

### 3. Verify the mount
```bash
mount | grep virtiofs
df -h /pool
```

### 4. Make it persistent (optional)
Add to `/etc/fstab`:
```
pool /pool virtiofs defaults 0 0
```

Then test with:
```bash
sudo mount -a