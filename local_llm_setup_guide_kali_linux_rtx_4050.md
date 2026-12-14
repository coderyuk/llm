# Local LLM Setup on Kali Linux (Dual-Boot + External NTFS Storage + RTX 4050)

This guide documents the complete process for mounting a shared Windows NTFS partition (`/dev/nvme0n1p4`) permanently in Kali Linux, installing proprietary NVIDIA drivers, and configuring Ollama to store and run local LLMs on an **RTX 4050 (6 GB VRAM)** without filling up the Kali root (`/`) partition.

---

## Prerequisites: Disable Windows Fast Startup

Before mounting a shared NTFS partition in Linux, disable **Fast Startup** in Windows. If enabled, Windows hibernates the NTFS filesystem state on shutdown, causing Linux to either refuse to mount the drive or mount it read-only to prevent corruption.

1. Boot into Windows.
2. Open **Control Panel → Power Options → Choose what the power buttons do**.
3. Click **Change settings that are currently unavailable**, uncheck **Turn on fast startup**, and save.
4. Perform a full **Restart** into Kali Linux.

---

## Step 1: Identify and Mount the Storage Partition

### 1.1 Inspect Partitions and Find the UUID
Run `lsblk -f` to list all partitions, filesystems, labels, UUIDs, and current mount points:

```bash
lsblk -f
```

![](images/lsblk.png)

Target partition selected for model storage:
* **Device:** `/dev/nvme0n1p4`
* **Filesystem:** `ntfs`
* **Label:** `New Volume`
* **UUID:** `FCE6731FE672D97A`
* **Free Space:** `17.4G` (87% used)
* **Current Mount Point:** `/run/media/ryuk/New Volume` *(temporary auto-mount created by Thunar)*

> **Why not use `/run/media/ryuk/New Volume`?** Ollama runs in the background as its own system user (`ollama`), which does not have permission to traverse into `/run/media/ryuk/`.

---

### 1.2 Unmount the Temporary Partition and Create a Permanent Mount Point
Close any Thunar windows or terminals inside `New Volume`, then unmount it:

```bash
sudo umount "/run/media/ryuk/New Volume"
```

![](images/unmounted.png)

Create the permanent mount directory and lock its underlying permissions:

```bash
sudo mkdir -p /mnt/data
sudo chmod 000 /mnt/data
```

> **Why `sudo chmod 000 /mnt/data`?**
> This acts as a **safety lock** to prevent Ollama from accidentally filling up your Kali `/` partition if `nvme0n1p4` ever fails to mount:
> * **When `nvme0n1p4` IS mounted:** Linux temporarily replaces the empty `/mnt/data` folder with the NTFS partition and applies your `/etc/fstab` permissions (`umask=000`), giving both `ryuk` and `ollama` full read/write access.
> * **When `nvme0n1p4` FAILS to mount:** The empty `/mnt/data` folder on your Kali `/` partition is exposed. Because `chmod 000` removes all permissions (`d---------`) for non-root users, Ollama immediately gets `Permission denied` instead of quietly dumping gigabytes of model weights onto your `/` partition.

---

### 1.3 Configure `/etc/fstab` for Automatic Mounting
Back up `/etc/fstab` before making any edits:

```bash
sudo cp /etc/fstab /etc/fstab.bak
```

Open `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Add the following line at the bottom (using `ntfs-3g`, since Kali's kernel may not have the `ntfs3` module enabled):

```text
UUID=FCE6731FE672D97A  /mnt/data  ntfs-3g  defaults,nofail,umask=000  0  0
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

![](images/nano.png)

> **Note:** If you initially use `ntfs3` and see `mount: /mnt/data: unknown filesystem type 'ntfs3'`, change `ntfs3` to `ntfs-3g`.

---

### 1.4 Test the Mount (Always Do This Before Rebooting)
Reload `systemd` and test all `/etc/fstab` entries:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

*Verification:* Both commands should complete silently with **zero error output**.

Confirm the partition is active and readable:

```bash
findmnt /mnt/data
ls /mnt/data
```

*Verification:* `findmnt` should show `SOURCE` as `/dev/nvme0n1p4` and `FSTYPE` as `fuseblk`, and `ls /mnt/data` should list your `New Volume` folders (`coderyuk`, `projects`, `games`, etc.).

![](images/mounted%20%20test.png)

The partition will now automatically mount to `/mnt/data` on every boot.

---

## Step 2: Install and Verify NVIDIA Drivers

Check if the proprietary NVIDIA driver is already active:

```bash
nvidia-smi
```

If it returns `nvidia-smi: command not found`, install the driver:

1. **Update package lists and install matching kernel headers** (required to build the NVIDIA kernel module):
   ```bash
   sudo apt update
   sudo apt install -y linux-headers-$(uname -r)
   ```
2. **Install the proprietary NVIDIA driver:**
   ```bash
   sudo apt install -y nvidia-driver
   ```
   > **Storage tip:** Skip `nvidia-cuda-toolkit` if your `/` partition is tight on space—Ollama bundles its own CUDA runtime libraries, saving 3–4 GB on `/`.
3. **Reboot** to unload `nouveau` and load the NVIDIA driver:
   ```bash
   sudo reboot
   ```
4. **Verify the driver is active:**
   ```bash
   nvidia-smi
   ```

![](images/nvidia-smi.png)

> **Troubleshooting:** If `nvidia-smi` says *"couldn't communicate with the NVIDIA driver"* after rebooting, check Secure Boot with `mokutil --sb-state`. If enabled, disable Secure Boot in BIOS.

---

## Step 3: Install and Configure Ollama (for `/mnt/data` and 6 GB VRAM)

### 3.1 Install Ollama and Create the Models Directory
```bash
curl -fsSL https://ollama.com/install.sh | sh
mkdir -p /mnt/data/ollama-models
```

### 3.2 Configure the `systemd` Service Override
Open Ollama's `systemd` drop-in override file:

```bash
sudo systemctl edit ollama.service
```

Paste the following block in the blank space **above** the `### Edits below this comment will be discarded` line:

```ini
[Unit]
RequiresMountsFor=/mnt/data

[Service]
Environment="OLLAMA_MODELS=/mnt/data/ollama-models"
Environment="OLLAMA_HOST=127.0.0.1:11434"
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
Environment="OLLAMA_CONTEXT_LENGTH=8192"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
```

**Correct placement:**
![](images/fix.png)

**Incorrect placement (will be discarded by `systemd`):**
![Incorrect placement below the discard comment](images/ollamafiledit.png)

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

### 3.3 Apply Changes and Verify the Service
```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
sudo systemctl status ollama
sudo ss -tulpn | grep 11434
```

*Verification:*
* `status` shows `active (running)` with `override.conf` loaded and your RTX 4050 detected via `CUDA`.
* `ss` confirms Ollama is listening only on `127.0.0.1:11434`.
* Press **`q`** to exit the `systemctl status` pager.

![](images/runcheck.png)

---

## Step 4: Download Models to `/mnt/data` (and Fix NTFS `chmod` Ownership)

### 4.1 Pull the Main Model
Pull `Huihui-Qwen3.5-9B-abliterated` (~6.6 GB in `Q4_K_M`):

```bash
ollama pull huihui_ai/qwen3.5-abliterated:9b
```

![](images/errror.png)

### 4.2 Fix `Error: chmod ... operation not permitted`
This error occurs because `ntfs-3g` defaults to making **`root`** the owner of all files on `/mnt/data`. Even though `umask=000` lets the `ollama` user write files, Linux only allows the **file owner** (or `root`) to run `chmod` on them.

1. **Find the `ollama` user's UID and GID:**
   ```bash
   id ollama
   ```
   *(In this setup: `uid=997(ollama) gid=973(ollama)`)*

   ![](images/id%20ollama.png)

2. **Stop Ollama and unmount `/mnt/data`:**
   ```bash
   sudo systemctl stop ollama
   sudo umount /mnt/data
   ```

3. **Update `/etc/fstab` with `uid`, `gid`, and `silent`:**
   ```bash
   sudo nano /etc/fstab
   ```
   Update the last line using your actual `uid` and `gid` numbers:
   ```text
   UUID=FCE6731FE672D97A  /mnt/data  ntfs-3g  defaults,nofail,uid=997,gid=973,umask=000,silent  0  0
   ```
   Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

   ![](images/mounting%20change.png)

4. **Reload, remount, and restart Ollama:**
   ```bash
   sudo systemctl daemon-reload
   sudo mount -a
   sudo systemctl start ollama
   ```
   *Verification:* Run `ls -ld /mnt/data/ollama-models`—the owner should now be `ollama ollama` instead of `root root`.

5. **Re-run the pull to finish writing the manifest:**
   ```bash
   ollama pull huihui_ai/qwen3.5-abliterated:9b
   ```
   *(Ollama verifies the already-downloaded 6.6 GB blob and completes with `success` in seconds.)*

   ![](images/success.png)

### 4.3 *(Optional)* Pull a Secondary Security Model
```bash
ollama pull hf.co/mradermacher/Foundation-Sec-8B-Reasoning-GGUF:Q4_K_M
```

![](images/othermodelinstallation.png)

### 4.4 Confirm Models Are Stored on `p4` (Not `/`)
```bash
ls -lh /mnt/data/ollama-models/blobs
df -h / /mnt/data
```

*Verification:* All multi-gigabyte blobs appear inside `/mnt/data/ollama-models/blobs` owned by `ollama:ollama`, and `/mnt/data` reflects the used space rather than `/`.

![](images/finalresultspave.png)

---

## Step 5: Run the Model and Verify GPU Offloading

1. Close heavy browser tabs so you have at least **5–6 GiB of free RAM** (`free -h`).
2. Start a chat session:
   ```bash
   ollama run huihui_ai/qwen3.5-abliterated:9b
   ```
3. Send a quick prompt, then open a **second terminal** while the model is loaded and run:
   ```bash
   ollama ps
   nvidia-smi
   ```

*Verification:* `ollama ps` shows `32%/68% CPU/GPU` with `8192` context, and `nvidia-smi` shows `llama-server` actively using ~`5156 MiB / 6141 MiB` of VRAM on the RTX 4050.

![](images/cpugpuusagewhenrunning.png)

---

## Step 6: Exiting and Unloading the Model

1. **Exit the chat prompt:**
   Type `/bye` (or press `Ctrl+D`).
   > *Note:* Exiting the chat does not immediately free VRAM—Ollama keeps the model loaded for 5 minutes by default.

2. **Immediately free VRAM and RAM:**
   ```bash
   ollama stop huihui_ai/qwen3.5-abliterated:9b
   ```
   *Verification:* `ollama ps` returns an empty list, and `nvidia-smi` drops back to idle (~33 MiB).

3. **(Optional) Stop the Ollama background service completely:**
   ```bash
   sudo systemctl stop ollama
   ```
   *(Use `sudo systemctl start ollama` when you want to run models again.)*

---

## Things to Look Out For

* **Watch disk space on `/` and `/mnt/data`:** After installing the NVIDIA driver and pulling two models, both `/` (2.9G free, 95% used) and `/mnt/data` (6.7G free, 95% used) are near capacity. Avoid filling either partition past 95% to prevent system slowdowns or NTFS degradation.
* **Never leave Windows hibernated:** If `/mnt/data` ever fails to mount or mounts read-only after booting Windows, boot back into Windows and perform a clean **Restart** (avoid forcing `ntfsfix` unless Windows cannot boot).
* **Free RAM before launching:** Check `free -h` if inference feels unusually slow. If Kali starts swapping, close browser tabs or lower `OLLAMA_CONTEXT_LENGTH` to `4096`.
* **Verify commands before running them:** Abliterated 8B–9B models won't warn you about destructive commands and can hallucinate tool flags or CVE details. Always verify flags with `man` or `--help`.
* **Keep the API local:** Never change `OLLAMA_HOST` to `0.0.0.0` on public or campus Wi-Fi, as Ollama has no built-in authentication.
* **Check logs if Ollama fails to start:**
  ```bash
  journalctl -u ollama -n 50 --no-pager
  ```