# Mounting Virtual Machine Disks to Host System

A practical guide for accessing files from VM disk images without starting the VM.

---

## Overview

Virtual machine disk images (`.vdi`, `.vmdk`, `.qcow2`) contain complete filesystems that can be mounted directly on your host system. This is useful for:

- Extracting files from a broken VM
- Data recovery without booting the VM
- Quick file access without VM overhead

---

## Quick Start

### Prerequisites

```bash
# Ubuntu/Debian
sudo apt install qemu-utils

# Fedora/RHEL
sudo dnf install qemu-img
```

### Basic Process

1. **Convert to raw format**
   ```bash
   qemu-img convert -O raw your-vm.vdi your-vm.raw
   ```

2. **Find partition layout**
   ```bash
   fdisk -l your-vm.raw
   ```

3. **Mount with offset**
   ```bash
   sudo mkdir -p /mnt/vm
   sudo mount -o loop,offset=$((START_SECTOR*512)) your-vm.raw /mnt/vm
   ```

4. **Copy files**
   ```bash
   cp -r /mnt/vm/home/user/Documents ~/recovered-files/
   ```

5. **Cleanup**
   ```bash
   sudo umount /mnt/vm
   sudo losetup -D
   ```

---

## Example: VirtualBox on Ubuntu

### Scenario
You have a `Ubuntu.vdi` file and need to extract files from it.

### Step 1: Convert to Raw

```bash
cd ~/VirtualBox\ VMs/Ubuntu/
qemu-img convert -O raw Ubuntu.vdi Ubuntu.raw
```

### Step 2: Inspect Partitions

```bash
fdisk -l Ubuntu.raw
```

**Example output:**
```
Disk Ubuntu.raw: 25 GiB, 26843545600 bytes, 52428800 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes

Device      Boot   Start      End  Sectors  Size Id Type
Ubuntu.raw1 *       2048 52426751 52424704   25G 83 Linux
```

**Key info:** Start sector = `2048`, Sector size = `512 bytes`

### Step 3: Mount the Filesystem

```bash
sudo mkdir -p /mnt/vm
sudo mount -o loop,offset=$((2048*512)) Ubuntu.raw /mnt/vm
```

**Understanding the offset:**
- `2048` = Start sector (from fdisk output)
- `512` = Bytes per sector (standard size)
- `2048 × 512 = 1,048,576` bytes to skip before the filesystem starts

The partition table and boot data occupy the first 2048 sectors. The actual Linux filesystem begins at sector 2048, so we calculate the byte offset to tell the mount command where to start reading.

### Step 4: Access Files

```bash
ls /mnt/vm
# Output: bin  boot  etc  home  usr  var  ...

cp -r /mnt/vm/home/ubuntu/Documents ~/recovered-files/
```

### Step 5: Unmount

```bash
sudo umount /mnt/vm
sudo losetup -D
```

---

## Troubleshooting

### Error: "overlapping loop device exists"

**Problem:** File already attached to a loop device.

**Solution:**
```bash
sudo losetup -a | grep Ubuntu.raw  # Find the loop device
sudo losetup -d /dev/loopX         # Detach it
sudo mount -o loop,offset=$((2048*512)) Ubuntu.raw /mnt/vm
```

### Error: "wrong fs type, bad superblock"

**Problem:** Trying to mount the entire disk instead of the partition.

**Solution:** Use the offset method shown above, or attach with partition mapping:
```bash
sudo losetup -Pf Ubuntu.raw
lsblk | grep loop  # Find loop13p1
sudo mount /dev/loop13p1 /mnt/vm
```

### Error: "target is busy"

**Problem:** Process still using the mount point.

**Solution:**
```bash
cd ~  # Navigate away from /mnt/vm
sudo fuser -k /mnt/vm  # Kill processes using it
sudo umount /mnt/vm
```

---

## Safety Notes

⚠️ **Important:**
- Always shut down the VM before mounting its disk
- Use read-only mode if unsure: `-o loop,offset=X,ro`
- Back up the original `.vdi` before converting
- Don't modify files while mounted (copying out is safe)

---

## Alternative Tools

For complex setups (LVM, encryption), use `libguestfs`:

```bash
sudo apt install libguestfs-tools
sudo guestmount -a Ubuntu.vdi -i --ro /mnt/vm
sudo guestunmount /mnt/vm
```

---

