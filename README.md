# Fix-Unable-to-Access-NTFS-External-Drive-on-Arch-Linux

**Symptom:** Files shows `Error mounting /dev/sdX5 at /run/media/<user>/<LABEL>: wrong fs type, bad option, bad superblock...`

**Cause:** The NTFS volume has the **dirty flag** set (not cleanly unmounted, or Windows left it hibernated / in Fast Startup). The kernel `ntfs3` driver refuses to mount it. The data is normally intact.

**This drive's layout (example):**

| Partition | Type | Label | Notes |
|---|---|---|---|
| `/dev/sda1` | ext4 | none | Shows in Files as "259 GB Volume". Mounts at `/run/media/lacan/<UUID>` |
| `/dev/sda3` | extended container | none | Never mount, edit or delete. Holds `sda5` |
| `/dev/sda5` | NTFS | KIMORI | Mounts at `/run/media/lacan/KIMORI` |

Device letters change after a replug (this drive was `sdc` once and `sda` another time), so always check with `lsblk` first.

---

## Part 1: Fix the dirty flag

**1. Find the device and the real error**

```bash
lsblk -f
sudo dmesg | tail -20
```

The giveaway lines:

```
ntfs3(sda5): volume is dirty and "force" flag is not set!
ntfs3(sda5): It is recommended to use chkdsk.
```

**2. Install the tools**

On current Arch, `ntfsfix` is **not** in `ntfs-3g`. It ships in `ntfsprogs`.

```bash
sudo pacman -S ntfs-3g ntfsprogs
```

To find which package owns a missing command:

```bash
sudo pacman -Fy
pacman -F ntfsfix
```

**3. Clear the dirty flag**

```bash
sudo ntfsfix -d /dev/sda5
```

`ntfsfix` clears the flag and fixes minor inconsistencies. It is not a full `chkdsk`.

**4. Mount it** (see Part 2).

---

## Part 2: Mount and unmount (every time you use the drive)

### Step 1: Check the current device names

```bash
lsblk -p -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
```

Confirm which letter the drive has now. The commands below use `sda`. Replace it if yours differs.

### Step 2: Mount

**Option A: Files (GUI).** Click each partition in the sidebar. The NTFS one is KIMORI, the ext4 one is "259 GB Volume".

**Option B: terminal (no sudo).**

```bash
udisksctl mount -b /dev/sda5
udisksctl mount -b /dev/sda1
```

Each command prints the path it mounted at:
- `sda5` (KIMORI): `/run/media/lacan/KIMORI`
- `sda1` (ext4): `/run/media/lacan/<UUID>`

**ext4 permissions (once only):** if you can read `sda1` but not write, fix ownership. Ownership is stored in the filesystem, so this survives remounts.

```bash
sudo chown lacan:lacan /run/media/lacan/15fd01c5-b9e9-4015-9e23-55fc0c3a2dfb
```

**Letter-proof alternative.** These names never change, even when `sda` becomes `sdc`:

```bash
udisksctl mount -b /dev/disk/by-label/KIMORI
udisksctl mount -b /dev/disk/by-uuid/15fd01c5-b9e9-4015-9e23-55fc0c3a2dfb
```

### Step 3: Unmount every partition when you are done

You unmount the **partitions**, never the disk itself. `umount /dev/sda` always says "not mounted".

First `cd ~` in any terminal that is inside the drive, and close any file windows or apps using it.

```bash
udisksctl unmount -b /dev/sda5
udisksctl unmount -b /dev/sda1
```

Or click the eject icon next to each partition in Files.

### Step 4: Flush and power off the drive

```bash
sync
sudo udisksctl power-off -b /dev/sda
```

`sync` forces any pending writes to finish. `power-off` spins the HDD down and detaches it cleanly.

### Step 5: Confirm, then unplug

```bash
lsblk -p
```

When `sda` is no longer listed, it is safe to pull the cable.

**Shortcut:** right-click the drive in Files and choose **Safely Remove**. This does steps 3 and 4 for you.

### If unmount says "target is busy"

Something is still using the drive: a terminal inside the mount, an open file, or a file manager window.

```bash
cd ~
sudo lsof +f -- /run/media/lacan/KIMORI
```

Close what it lists, then retry the unmount.

---

## Troubleshooting

**`ntfsfix` reports the volume is hibernated (Windows Fast Startup)**

Best fix: boot Windows and do a full shutdown:

```cmd
shutdown /s /t 0
```

Last resort, which discards anything left open in Windows on that drive:

```bash
sudo mount -t ntfs-3g -o remove_hiberfile /dev/sda5 /mnt
```

Then `cd ~` and `sudo umount /mnt` when finished.

**Just need the files, no changes to the disk**

A read-only mount writes nothing, even on a dirty volume:

```bash
sudo mount -t ntfs3 -o ro,force /dev/sda5 /mnt
```

When finished:

```bash
cd ~
sudo umount /mnt
```

**Want the thorough repair**

From Windows, run `chkdsk /f X:` (replace `X` with the drive letter).

**`command not found` after installing**

```bash
hash -r
```

Or open a new terminal.

**`udisksctl mount` still fails with the same error**

The flag was not cleared. Re-run `sudo ntfsfix -d /dev/sda5` and check `sudo dmesg | tail -20` for the new message.

---

## Prevention

- Always unmount **both** partitions, run `sync`, then power off, before unplugging.
- Wait for the unmount or eject to finish. Don't pull the cable while the drive light is blinking.
- Run `sync` after large copies, especially on USB HDDs.
- Use a direct USB port and a good cable, with no hub.
- On dual-boot or shared drives, disable Windows Fast Startup.
- Never run `fsck`, `ntfsfix` or `chkdsk` on a mounted filesystem.
- Don't format the drive until repairs have been tried.

---

## Quick reference

**Fix (only when the mount fails):**

```bash
lsblk -f
sudo dmesg | tail -20
sudo pacman -S ntfs-3g ntfsprogs
sudo ntfsfix -d /dev/sda5
```

**Mount:**

```bash
udisksctl mount -b /dev/sda5
udisksctl mount -b /dev/sda1
```

**Unmount and remove:**

```bash
cd ~
udisksctl unmount -b /dev/sda5
udisksctl unmount -b /dev/sda1
sync
sudo udisksctl power-off -b /dev/sda
```
