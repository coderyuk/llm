mounting the storage----

1. run lsblk -l and select the partition that you want to keep the downloaded models in

![](images/lsblk.png)

i want to use the ------ nvme0n1p4 ntfs New Volume fce6731fe672d97a 17.4G 87% /run/media/ryuk/new volume

fce6731fe672d97a ------ this is the uuid of the partition

also we can see that the partition is currently mounted to /run/media/ryuk/new volume this is the default temporary folder to which the linux thunar folder view mounted this partition to so that i could use it

2. unmount this partition and mount it to a folder permanently

sudo umount "/run/media/ryuk/New Volume"

this will unmount the partition

![](images/unmounted.png)

sudo mkdir -p /mnt/data

this is the folder that we are going to mount the partition permanently to

sudo chmod 000 /mnt/data

we are changing the permissions to this folder no user group or other can read write or execute this folder but we will change this later on

the exact reason to why we use this command
sudo chmod 000 /mnt/data acts as a safety lock to stop Ollama from accidentally filling up your Kali / partition if nvme0n1p4 ever fails to mount.

It works because the folder's permissions behave differently depending on whether the drive is mounted:

    When nvme0n1p4 IS mounted (normal state): Linux temporarily replaces the empty /mnt/data folder with your NTFS partition and applies your fstab permissions (umask=000). Both ryuk and ollama get full read/write access as expected.

    When nvme0n1p4 FAILS to mount (e.g., Windows hibernates or Fast Startup locks NTFS): The empty /mnt/data folder sitting on your Kali / partition is exposed again. Because chmod 000 removes all permissions (d---------) for non-root users, the ollama service immediately hits Permission denied instead of quietly dumping a 6.6 GB model onto your / drive—which only has 6.8G free—and crashing Kali
    .

Back up /etc/fstab before editing it:

sudo cp /etc/fstab /etc/fstab.bak

Open /etc/fstab:

sudo nano /etc/fstab

Add this exact line at the bottom (use the UUID from step 3):

UUID=FCE6731FE672D97A /mnt/data ntfs-3g defaults,nofail,umask=000 0 0

![](images/nano.png)

Reload systemd and test the mount:

sudo systemctl daemon-reload
sudo mount -a

Verification: Both commands should complete silently with zero error output.

Confirm the partition is active:

findmnt /mnt/data
ls /mnt/data

Verification: findmnt should show SOURCE as /dev/nvme0n1p4 and FSTYPE as ntfs3, and ls /mnt/data should list your New Volume folders (coderyuk, projects, games, etc.).

![](images/mounted%20%20test.png)

now the drive is successfully mounted and because we added the file in /etc/fstab it will automatically remount when we start the system

3. nvidia softwares

run 3. nvidia softwares

run 3. nvidia softwares

run

nvidia-smi

if it shows command not found follow these steps

Install the NVIDIA Driver on Kali

--Update package lists and ensure your kernel headers are installed (required to build the NVIDIA kernel module):

sudo apt update
sudo apt install -y linux-headers-$(uname -r)

--Install the proprietary NVIDIA driver:

sudo apt install -y nvidia-driver

--reboot

sudo reboot

--Confirm the driver is active:

nvidia-smi

![](images/nvidia-smi.png)

4. Install and Configure Ollama for p4 and 6 GB VRAM

Install Ollama:

curl -fsSL https://ollama.com/install.sh | sh

Create the models folder on your mounted p4 partition:

mkdir -p /mnt/data/ollama-models

Open Ollama's systemd override file:

sudo systemctl edit ollama.service

Paste the following block under the top comment section (above the ### Lines below this comment will be discarded line):

[Unit]
RequiresMountsFor=/mnt/data

[Service]
Environment="OLLAMA_MODELS=/mnt/data/ollama-models"
Environment="OLLAMA_HOST=127.0.0.1:11434"
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
Environment="OLLAMA_CONTEXT_LENGTH=8192"
Environment="OLLAMA_MAX_LOADED_MODELS=1"

![](images/fix.png)
this below is incorrect

![not this is in correct](images/ollamafiledit.png)

Reload systemd and restart Ollama:

sudo systemctl daemon-reload
sudo systemctl restart ollama

Verify your config took effect:

sudo systemctl status ollama
sudo ss -tulpn | grep 11434

Confirm the service is active (running) and listening only on 127.0.0.1:11434.

![](images/runcheck.png)
use q to exit this

5. Download the Model(s) to p4

   Pull your main all-rounder model (Huihui-Qwen3.5-9B-abliterated, ~6.6 GB in Q4_K_M):
   Bash

   ollama pull huihui_ai/qwen3.5-abliterated:9b

![](images/errror.png)

The chmod ... operation not permitted error happened because ntfs-3g defaults to making root the owner of everything on /mnt/data
. While umask=000 let the ollama user write the file, Linux only allows the file owner (or root) to run chmod on it.

Find the ollama user's UID and GID:

id ollama

Verification: Note the two numbers shown for uid= and gid= (for example, uid=998(ollama) gid=998(ollama)).

Stop Ollama and unmount /mnt/data:

sudo systemctl stop ollama
sudo umount /mnt/data

Verification: Both commands finish with no errors. (If umount says target is busy, close any Thunar window or terminal open inside /mnt/data.)

Update /etc/fstab with uid, gid, and silent:

sudo nano /etc/fstab

Edit the last line to include the uid and gid numbers from Step 1 (replace 998 with your actual numbers):
Plaintext

UUID=FCE6731FE672D97A /mnt/data ntfs-3g defaults,nofail,uid=998,gid=998,umask=000,silent 0 0

Save and exit (Ctrl+O, Enter, Ctrl+X).
Verification: The options column has no spaces and uses your exact uid and gid from Step 1.

Reload, remount, and restart Ollama:

sudo systemctl daemon-reload
sudo mount -a
sudo systemctl start ollama

Verification: Run ls -ld /mnt/data/ollama-models—it should now show ollama ollama as the owner instead of root root.

Re-run the pull to finish writing the manifest:
Bash

ollama pull huihui_ai/qwen3.5-abliterated:9b

![](images/id%20ollama.png)
![](images/mounting%20change.png)

![](images/success.png)
(Optional) If you also want the security-specialized model (Foundation-Sec-8B-Reasoning, ~5–5.6 GB):
Bash

    ollama pull hf.co/mradermacher/Foundation-Sec-8B-Reasoning-GGUF:Q4_K_M

![](images/othermodelinstallation.png)

    Confirm the weights actually landed on p4 and not on /:
    Bash

    ls -lh /mnt/data/ollama-models/blobs
    df -h / /mnt/data

    Verification: /mnt/data free space should drop by ~6.6 GB (from 17.4G to ~10.8G), while / stays unchanged at ~6.8G free

![](images/finalresultspave.png)
Step 6: Run and Verify GPU Offloading

    Close heavy browser tabs so you have at least 5–6 GiB of free RAM (free -h).

    Start a chat session:
    Bash

    ollama run huihui_ai/qwen3.5-abliterated:9b

    Ask a quick question, then open a second terminal while it's loaded and run:
    Bash

    ollama ps
    nvidia-smi

![](images/cpugpuusagewhenrunning.png)
------------i have not reviewed them just adding them for completion right now
Things to Look Out For

    Watch free space on p4: With 17.4G currently free, qwen3.5-abliterated:9b (6.6 GB) leaves ~10.8G—plenty of room
    . If you pull the second 8B model too (~5–5.6 GB), you'll be down to ~5G free; avoid letting an NTFS partition fill past 95% or Windows and Linux performance will degrade.
    image_c0c3fc.jpg

    Never leave Windows hibernated: If you ever dual-boot into Windows and later see /mnt/data fail to mount or throw Read-only file system in Kali, it means Windows didn't do a clean shutdown. Boot back into Windows and run a clean Restart (avoid forcing ntfsfix unless you can't boot Windows).

    Free RAM before launching: Check free -h if the model feels unusually slow. If Kali starts swapping, close browser tabs or drop context length to 4096 (OLLAMA_CONTEXT_LENGTH=4096).

    Verify commands before running them: Abliterated 8B–9B models won't warn you about destructive commands and occasionally hallucinate tool flags or CVE details. Always double-check suggested flags with man or --help, and never copy-paste sudo commands blindly.

    Keep the API local: Never switch OLLAMA_HOST to 0.0.0.0 on hostel or campus Wi-Fi, since Ollama has no built-in login screen.

    Check logs if Ollama refuses to start: Run journalctl -u ollama -n 50 --no-pager—it prints the exact OLLAMA_ variables loaded and any permission or mount error immediately.

exiting the model------------reviewed

1. Exit the Chat Session

Inside the ollama run prompt, type:
Plaintext

/bye

(Or press Ctrl+D.)

Note: Exiting the chat does not immediately free your VRAM—Ollama keeps the model loaded in the background for 5 minutes by default in case you start another prompt. 2. Immediately Unload the Model (Free VRAM & RAM Now)

If you want your 5+ GB of VRAM and system RAM back right away, run:
Bash

ollama stop huihui_ai/qwen3.5-abliterated:9b

Verification: Run ollama ps—it should return an empty list, and nvidia-smi should show VRAM usage back down near idle (~33 MiB).
