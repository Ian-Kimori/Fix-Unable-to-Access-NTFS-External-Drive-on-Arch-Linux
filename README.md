# Fix-Unable-to-Access-NTFS-External-Drive-on-Arch-Linux

**Symptom:** Files shows `Error mounting /dev/sdX5 at /run/media/<user>/<LABEL>: wrong fs type, bad option, bad superblock...`

**Cause:** The NTFS volume has the **dirty flag** set (not cleanly unmounted, or Windows left it hibernated / in Fast Startup). The kernel `ntfs3` driver refuses to mount it. The data is normally intact.

---

## 1. Find the device

Device letters can change after a replug, so check first.

```bash
lsblk -f
```

Look for the partition with `FSTYPE` = `ntfs` and your drive's label (e.g. `KIMORI` -> `/dev/sda5`).

## 2. Confirm the real error

```bash
sudo dmesg | tail -20
```

The giveaway lines:

```
ntfs3(sda5): volume is dirty and "force" flag is not set!
ntfs3(sda5): It is recommended to use chkdsk.
```

## 3. Install the tool that provides `ntfsfix`

On current Arch, `ntfsfix` is **not** in `ntfs-3g`. It ships in `ntfsprogs`.

To find which package owns a binary:

```bash
sudo pacman -Fy
pacman -F ntfsfix
```

Install it:

```bash
sudo pacman -S ntfsprogs
```

## 4. Clear the dirty flag

```bash
sudo ntfsfix -d /dev/sda5
```

`ntfsfix` clears the dirty flag and fixes minor inconsistencies. It is not a full `chkdsk`.

## 5. Mount on the default path

**Option A: Files (GUI).** Click the drive in the sidebar. It mounts at `/run/media/lacan/KIMORI`.

**Option B: udisks (terminal, no sudo).**

```bash
udisksctl mount -b /dev/sda5
```

**Option C: plain `mount`.**

```bash
sudo mkdir -p /run/media/lacan/KIMORI
sudo mount -t ntfs-3g /dev/sda5 /run/media/lacan/KIMORI
```

udisks (A or B) is cleaner: it sets ownership so your user can read and write, and removes the directory on eject.

## 6. Unmount cleanly

```bash
sync
udisksctl unmount -b /dev/sda5
```

Or use the eject button in Files and wait for it to finish before unplugging.

---

## Troubleshooting

**`ntfsfix` reports the volume is hibernated (Windows Fast Startup)**

Best fix: boot Windows and do a full shutdown:

```cmd
shutdown /s /t 0
```

Or discard the hibernation state from Linux (loses anything left open in Windows on that drive):

```bash
sudo mount -t ntfs-3g -o remove_hiberfile /dev/sda5 /run/media/lacan/KIMORI
```

**Just need the files, no changes to the disk**

Read-only mount works even on a dirty volume:

```bash
sudo mount -t ntfs3 -o ro,force /dev/sda5 /run/media/lacan/KIMORI
```

**Want the thorough repair**

From Windows, run `chkdsk /f X:` (replace `X` with the drive letter).

**`command not found` after installing**

```bash
hash -r
```

Or open a new terminal.

---

## Prevention

- Always eject/unmount before unplugging, and wait for it to finish.
- Run `sync` after large copies, especially on USB HDDs.
- On dual-boot or shared drives, disable Windows Fast Startup.
- Never run `fsck`/`ntfsfix` on a mounted filesystem.
- Don't format the drive until repairs have been tried.

## Quick reference

```bash
lsblk -f
sudo dmesg | tail -20
sudo pacman -S ntfsprogs
sudo ntfsfix -d /dev/sda5
udisksctl mount -b /dev/sda5
```
