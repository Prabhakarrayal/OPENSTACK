# Windows Server 2022 Golden Image Runbook for OpenStack & Ceph RBD

This runbook is a complete, end-to-end guide for building, converting, uploading, verifying, and publishing a **100% OpenStack-compatible Windows Server 2022 Golden Image** backed by **Ceph RBD**.

It is written in plain English with clear analogies, natural **Checkpoint Pauses**, exact **Host / User / Path** headers above every command, and **Expected vs. Unexpected Output** troubleshooting—so that even someone outside our environment can follow it from scratch and build a rock-solid image.

- ### TO MAKE THE STEPS MORE UNDERSTANDABLE I HAVE MADE A MD(MARKDOWN) OF ALL THE THINGS I DID BUT IN A PERFECT SEQUENCE SO THAT IT IS EASY TO UNDERSTAND:-- 
  **[>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>> CLICK HERE <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<](https://github.com/Prabhakarrayal/OPENSTACK/blob/main/windows_server_2022_golden_image_master_cheat_sheet.md)**

---

## **1. The Model: What Makes an Image "100% OpenStack-Ready"?**

Think of a **Golden Image** like a **cookie cutter** (or a factory blueprint), not a finished house. Every time a user clicks **Launch Instance**, OpenStack stamps out a brand-new virtual machine from this mold. If the mold is missing drivers, has a broken firewall, or is locked to one computer's identity, every VM stamped from it will be broken.

To be truly production-ready in OpenStack, a Windows Server 2022 image must have **five pillars**:

1. **VirtIO Drivers (The Translators):**

   * *Analogy:* By default, Windows only knows how to talk to physical hardware (SATA disks, Intel NICs). In OpenStack (KVM/QEMU), hardware is virtualized. VirtIO drivers are the "translators" that let Windows talk directly to the hypervisor at near-native speed.

   * *Required Drivers & Services:* `viostor` (storage), `NetKVM` (network), `vioserial` (hypervisor communication), `BalloonService` (dynamic memory management), and `QEMU-GA` (QEMU Guest Agent for graceful shutdowns and live snapshots).

2. **Cloudbase-Init (The First-Boot Butler):**

   * *Analogy:* When a new VM boots, it needs someone to unpack its bags—set its hostname, inject the admin password, and **automatically expand the `C:` drive** to match the size of the Cinder volume the user ordered (e.g., growing a 25 GiB image into a 40 GiB or 100 GiB disk automatically).

3. **Remote Access (RDP + Firewall):**

   * Windows must accept Remote Desktop (`TCP 3389`) out of the box.

   * *Best Practice:* Instead of turning Windows Firewall completely **OFF** (which leaves internal ports exposed), keep Windows Firewall **ON** and explicitly enable the **Remote Desktop (TCP 3389)** and **ICMPv4 (Ping)** rules. External access is still controlled by OpenStack Security Groups.

4. **Sysprep Generalization (The Identity Reset):**

   * *Analogy:* Every Windows installation has a unique fingerprint called a **SID** (Security Identifier). If you clone a Windows disk without running `Sysprep`, every VM in your cloud will have the same fingerprint, causing networking and domain conflicts. Sysprep wipes the machine-specific identity and prepares Windows for a clean first-boot setup (OOBE).

5. **RAW Disk Format on Ceph RBD (Instant Cloning):**

   * Explained in detail right below—this is one of the most important concepts in OpenStack + Ceph.

## **2. RAW vs. QCOW2 on Ceph RBD (And How to Convert Between Them)**

### Why RAW Is Preferred for Both Linux and Windows on Ceph

* **QCOW2** is like a **ZIP file** for a hard drive. It is small and great for storing on a laptop, USB drive, or transferring over a network.

* **RAW** is an **uncompressed, flat disk**. It takes up its full virtual size on disk, but Ceph RBD understands it natively.

When your Glance image is stored in **RAW** format on **Ceph RBD**, Ceph uses **Copy-on-Write (CoW) cloning**. Launching a VM does not copy 25 GiB of data—it creates an instant pointer to the master image in milliseconds.

* **For Linux (e.g., Ubuntu, \~2–5 GiB):** `RAW` is preferred because VMs boot up super fast without waiting for format conversion.

* **For Windows (25 GiB+):** `RAW` is **essential**. If you upload a `QCOW2` Windows image to a Ceph-backed OpenStack cloud, Cinder has to download the entire `QCOW2` file, convert it to `RAW` on the fly, and write 25+ GiB into Ceph *every single time* someone launches a VM. This takes so long that OpenStack frequently hits its **Block Device Mapping / Build Timeout error** and fails the VM launch.

### Conversion Cheat Sheet (`qemu-img`)

```
# Where to run: Local Linux Build Host or Jump/Management Host | User: root (or sudo) | Path: /path/to/images
# Convert QCOW2 -> RAW (Before uploading to OpenStack Glance)
qemu-img convert -f qcow2 -O raw -p source-image.qcow2 target-image.raw

```

```
# Where to run: Local Linux Build Host or Jump/Management Host | User: root (or sudo) | Path: /path/to/images
# Convert RAW -> QCOW2 (Compressed, for archiving, backups, or USB transfer)
qemu-img convert -f raw -O qcow2 -c -p source-image.raw target-image.qcow2

```

```
# Where to run: Local Linux Build Host or Jump/Management Host | User: root (or sudo) | Path: /path/to/images
# Verify Image Format & Virtual Size
qemu-img info target-image.raw

```

* **Expected Output:** `file format: raw`, `virtual size: 25 GiB (26843545600 bytes)`.

## **3. Golden Precautions (Read Before Starting)**

1. **Never Unplug a Mounted USB Drive Without `umount`:**

   * Pulling a USB stick while mounted leaves a dead mount entry in the Linux kernel. Plugging it back in later creates **stacked mounts** (e.g., `/dev/sdb1` $\rightarrow$ `/dev/sde1` $\rightarrow$ `/dev/sdf1` all stacked on `/mnt/pendrive`), causing `Input/output error` and `Device or resource busy`.

2. **Check Disk Space Before Converting to RAW:**

   * A 12 GiB `.qcow2` file expands to its full virtual size (`25 GiB`) when converted to `.raw`. Always run `df -h` on your destination folder (or `/tmp` if using RAM-backed `tmpfs`) before converting.

3. **Never Use Wildcards with `rm -rf` on Controllers:**

   * Always delete exact filenames (e.g., `rm -fv /home/ubuntu/win2022-golden-25g.raw`) so you never accidentally wipe backups or other engineers' files.

4. **Deleting Local Staging Files Does NOT Delete Glance Images:**

   * Once `openstack image create` finishes, Glance stores an independent copy inside Ceph RBD. Deleting the local `.raw` file on your controller or jump host is 100% safe.

## **4. Phase 1: Download Required ISOs & Software**

Before creating the build VM on your local Linux workstation (with KVM/QEMU installed), download these **three** items into a clean folder (for example, `/var/lib/libvirt/images/iso/`):

1. **Windows Server 2022 Evaluation ISO (64-bit):**

   * Official Link: [Microsoft Evaluation Center — Windows Server 2022](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022)

   * Save as: `SERVER_EVAL_x64FRE_en-us.iso`

2. **VirtIO Drivers ISO (`virtio-win.iso`):**

   * Official Link: [Fedora VirtIO-Win Stable ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

   * Save as: `virtio-win.iso`

3. **Cloudbase-Init (64-bit MSI):**

   * Official Link: [Cloudbase-Init Stable x64 MSI](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi)

   * *(You can download this directly inside the Windows VM once networking is up, or pre-download it.)*

```
# Where to run: Local Linux Build Host | User: root (or sudo) | Path: /var/lib/libvirt/images/iso
mkdir -p /var/lib/libvirt/images/iso
cd /var/lib/libvirt/images/iso

# Download the stable VirtIO drivers ISO directly
wget https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

# Verify both ISOs are present
ls -lh /var/lib/libvirt/images/iso/

```

* **Expected Output:** Both `SERVER_EVAL_x64FRE_en-us.iso` (\~4.7 GiB) and `virtio-win.iso` (\~600–700 MiB) appear in the directory.

> **⏸️ Checkpoint Pause 1:** You now have your Windows OS installer and your VirtIO "translators" ready on your local Linux host. Next, we create the empty 25 GiB virtual disk and boot the build VM.

## **5. Phase 2: Create the Build VM (Two Ways: GUI via VMM or Host CLI)**

You can create the Windows Server 2022 build VM on your local Linux workstation in **two ways**. Choose whichever you are most comfortable with—both produce the exact same `win2022-golden-25g-master.qcow2` disk.

### **Option A: GUI Method — Virtual Machine Manager (`virt-manager` / VMM)**

This is the easiest visual way to build the image on a desktop Linux machine:

1. Open **Virtual Machine Manager (`virt-manager`)** and click **Create a new virtual machine**.

2. Choose **Local install media (ISO image or CDROM)** $\rightarrow$ Browse to `SERVER_EVAL_x64FRE_en-us.iso`.

3. Set **Memory:** `4096 MiB` (4 GiB) and **CPUs:** `2` or `4`.

4. **Storage:** Create a `25 GiB` disk (`win2022-golden-25g-master.qcow2`).

5. **CRITICAL:** On the final summary screen, check **"Customize configuration before install"** and click **Finish**.

6. Inside the Hardware Customization window:

   * **Overview** $\rightarrow$ **Firmware:** Keep **BIOS** (Legacy BIOS, matching standard OpenStack flavors unless your cloud specifically requires UEFI).

   * **Disk 1:** Change **Disk bus** from `SATA` to **`VirtIO`**.

   * **NIC:** Change **Device model** from `e1000e` to **`virtio`**.

   * **Add Hardware** $\rightarrow$ **Storage** $\rightarrow$ **CDROM device:** Attach `virtio-win.iso` as a second CD-ROM drive (this usually shows up as **`E:\`** inside Windows).

7. Click **Begin Installation**.

8. **Pro Tip (Popping Out the VM Screen):** In VMM, double-click the running VM to open its console in a **separate standalone window** (and click the fullscreen/scale icon if needed). This keeps your VM display clean and separate from the VMM manager window while you work.

### **Option B: CLI Method — From Your Local Linux Host (`root` / `sudo`)**

If you prefer a fast, repeatable one-command launch from your Linux terminal:

```
# Where to run: Local Linux Build Host | User: root | Path: /var/lib/libvirt/images
# 1. Create the exact 25 GiB QCOW2 master disk
qemu-img create -f qcow2 /var/lib/libvirt/images/win2022-golden-25g-master.qcow2 25G

# 2. Launch the build VM with VirtIO disk, VirtIO NIC, and both ISOs attached
virt-install \
  --name win2022-golden-build \
  --ram 4096 \
  --vcpus 2 \
  --os-variant win2k22 \
  --disk path=/var/lib/libvirt/images/win2022-golden-25g-master.qcow2,format=qcow2,bus=virtio \
  --disk path=/var/lib/libvirt/images/iso/SERVER_EVAL_x64FRE_en-us.iso,device=cdrom \
  --disk path=/var/lib/libvirt/images/iso/virtio-win.iso,device=cdrom \
  --network network=default,model=virtio \
  --graphics spice,listen=127.0.0.1 \
  --boot cdrom,hd \
  --noautoconsole

```

* **Expected Output:** `Domain creation completed.`

* Open the popped-out console screen anytime using `virt-viewer --connect qemu:///system win2022-golden-build &` or by double-clicking it in `virt-manager`.

## **6. Phase 3: Install Windows Server 2022 & Configure Inside the VM**

### **Step 3.1: Windows Setup & Loading the VirtIO Disk Driver (`E:\`)**

1. Boot from the Windows ISO, choose Language/Keyboard, and click **Install now**.

2. Select **Windows Server 2022 Standard Evaluation (Desktop Experience)** $\rightarrow$ Accept license $\rightarrow$ **Custom: Install Windows only (advanced)**.

3. **Expected "Blank Disk" Screen:** Windows will say *"We couldn't find any drives."* This is completely normal! Windows doesn't have the VirtIO storage translator yet.

4. Click **Load driver** $\rightarrow$ **Browse** $\rightarrow$ expand the VirtIO CD drive (usually **`E:\`**) $\rightarrow$ select:

   * `E:\viostor\2k22\amd64` (or `E:\amd64\2k22`)

   * Click **OK** $\rightarrow$ select **Red Hat VirtIO SCSI controller** $\rightarrow$ **Next**.

5. Your **25.0 GB Unallocated Space** will now appear! Click **Next** to install Windows.

6. Set a temporary `Administrator` password and log in to the Desktop.

### **Step 3.2: Install VirtIO Guest Tools & Enable Copy-Paste (`E:\`)**

Right after logging in, your network card won't have a driver yet, and **copy-paste between your Linux laptop and the VM won't work yet**. Fixing both takes 1 minute:

1. Open **File Explorer** inside the Windows VM and go to the VirtIO CD drive (**`E:\`**).

2. Double-click **`E:\virtio-win-guest-tools.exe`** and run through the installer.

   * *What this installs in one shot:* `NetKVM` (VirtIO network), `vioserial`, `BalloonService`, `QEMU-GA` (QEMU Guest Agent), **and the SPICE Guest Agent (`vdagent`)** which immediately enables **seamless copy-paste** and dynamic screen resizing in your popped-out VMM window!

3. *(Optional)* Verify in **Device Manager** that there are no yellow warning triangles under *Network adapters* or *System devices*.

> **⏸️ Checkpoint Pause 2:** You now have a running Windows Server 2022 VM with full VirtIO drivers, internet access (via libvirt NAT), and working copy-paste!

### **Step 3.3: Enable RDP & Configure Windows Firewall (Keep Firewall ON)**

Open **Administrator Command Prompt** inside the Windows VM and paste these commands:

```
:: Where to run: Inside Windows Build VM | User: Administrator | Path: C:\Windows\system32
:: 1. Enable Remote Desktop (RDP) in the Windows Registry
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f

:: 2. Keep Windows Firewall ON, and explicitly allow Remote Desktop (TCP 3389)
netsh advfirewall firewall set rule group="Remote Desktop" new enable=Yes

:: 3. Allow ICMPv4 (Ping) so admins/clients can test connectivity
netsh advfirewall firewall add rule name="Allow ICMPv4-In" protocol=icmpv4:8,any dir=in action=allow

```

* **Expected Output:** `The operation completed successfully.` and `Ok.`

### **Step 3.4: Install & Configure Cloudbase-Init**

1. Open Edge inside the Windows VM and download `CloudbaseInitSetup_Stable_x64.msi` from [cloudbase.it](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi).

2. Run the MSI installer:

   * **Username:** `Administrator`

   * **Serial port for logging:** `COM1`

   * **Check:** `Run Cloudbase-Init service as LocalSystem`

   * On the final screen, **UNCHECK** *"Run Sysprep"* for now so we can verify the config file first.

3. Open `C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\cloudbase-init.conf` in Notepad and confirm it contains the OpenStack metadata services and volume-expansion plugin:

   * `metadata_services=cloudbaseinit.metadata.services.httpservice.HttpService,cloudbaseinit.metadata.services.configdrive.ConfigDriveService`

   * `plugins=...cloudbaseinit.plugins.windows.extendvolumes.ExtendVolumesPlugin...`

### **Step 3.5: Generalize with Sysprep & Shut Down**

Open **Administrator Command Prompt** inside the Windows VM and run:

```
:: Where to run: Inside Windows Build VM | User: Administrator | Path: C:\Windows\system32
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown /mode:vm

```

* **Expected Output:** Sysprep runs for 1–2 minutes and **powers off the VM cleanly**.

* **CRITICAL:** **Do NOT boot this VM again!** Booting it would trigger first-boot OOBE and ruin the Sysprep generalization. Your golden `.qcow2` file (`/var/lib/libvirt/images/win2022-golden-25g-master.qcow2`) is now ready.

> **⏸️ Checkpoint Pause 3:** Your master `.qcow2` mold is complete. Copy `win2022-golden-25g-master.qcow2` onto an `exfat` USB pendrive (or transfer it directly over the network) to move it to your OpenStack environment.

## **7. Phase 4: Convert QCOW2 $\rightarrow$ RAW & Transfer to OpenStack Controller**

If you carried the `.qcow2` on an `exfat` USB pendrive to your jump/management server:

### **Step 4.1: Mount the USB Read-Only & Convert to RAW**

```
# Where to run: Jump/Management Host (e.g., management) | User: root | Path: /root
# 1. Identify the USB partition (look for TRAN=usb and FSTYPE=exfat)
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,TRAN

# 2. Mount read-only to a fresh directory (avoid stale /mnt folders)
mkdir -p /root/usb_win2022
mount -o ro /dev/sdX1 /root/usb_win2022

# 3. Check free space in /tmp (needs >= 26 GiB free)
df -h /tmp

# 4. Convert directly from USB to /tmp as RAW (never copies the .qcow2 to local disk)
qemu-img convert -f qcow2 -O raw -p /root/usb_win2022/win2022-golden-25g-master.qcow2 /tmp/win2022-golden-25g.raw

```

* **Expected Output:** Progress bar reaches `(100.00/100%)` and exits cleanly.

* **Unexpected Output & Fix:**

  * *Error:* `ls: reading directory '/mnt/pendrive': Input/output error` or `rmdir: Device or resource busy`.

  * *Cause:* A USB drive was previously pulled out without unmounting, leaving **stacked mounts** (e.g., `/dev/sdb1`, `/dev/sde1`, `/dev/sdf1` stacked on the same folder).

  * *Fix:* Run `findmnt /mnt/pendrive` to see how many layers are stacked, then run `umount -l /mnt/pendrive` once for **each** layer until `findmnt` returns blank. Always use a clean mount point like `/root/usb_win2022`.

### **Step 4.2: Unmount USB Safely & SCP the RAW Image to Controller**

```
# Where to run: Jump/Management Host (e.g., management) | User: root | Path: /root
# 1. Always cd out of the mount folder before unmounting
cd /root
umount /root/usb_win2022
rmdir /root/usb_win2022

# 2. Copy the 25 GiB RAW image to the OpenStack Controller
scp /tmp/win2022-golden-25g.raw ubuntu@<CONTROLLER_IP>:/home/ubuntu/

```

* **Expected Output:** `100%` transfer complete.

## **8. Phase 5: Upload to OpenStack Glance (Private First)**

```
# Where to run: OpenStack Controller (e.g., theserver1) | User: root (osp venv) | Path: /root
source /opt/osp/bin/activate
source /etc/kolla/admin-openrc.sh

openstack image create "Windows-Server-2022-Std-Eval-raw" \
  --file /home/ubuntu/win2022-golden-25g.raw \
  --disk-format raw \
  --container-format bare \
  --min-disk 25 \
  --min-ram 4096 \
  --private \
  --property os_type=windows \
  --property os_distro=windows \
  --property hw_disk_bus=virtio \
  --property hw_vif_model=virtio \
  --property hw_qemu_guest_agent=yes

```

* **Why `--private` first?** Never publish an untested image to all projects. Keep it `--private` until you verify boot, `C:` expansion, internet, and RDP.

* **Expected Output:** `status: active`, `disk_format: raw`, `size: 26843545600` (`25 GiB`), `visibility: private`, and `properties` showing `direct_url='rbd://.../snap'`.

* **Unexpected Output & Fix:**

  * *Error:* `status: killed` or `413 Request Entity Too Large`.

  * *Fix:* Check Ceph pool free space (`ceph df`) and Glance API logs. Confirm the `.raw` file is not truncated (`ls -l /home/ubuntu/win2022-golden-25g.raw` should be exactly `26843545600` bytes).

## **9. Phase 6: Launch a Verification VM & Run Live Checks**

Launch a test VM (e.g., `17dec-test`) from Horizon or CLI:

* **Flavor:** At least `4 GiB RAM` (e.g., `m1.medium`).

* **Boot From Volume:** **Yes — 40 GiB** (larger than the 25 GiB image so we can prove Cloudbase-Init auto-expands `C:`).

### **Step 6.1: Inside the Test VM (Horizon VNC Console)**

Log in, set the first-boot Administrator password, open **Administrator Command Prompt**, and run:

```
:: Where to run: Inside Test VM (Horizon Console) | User: Administrator | Path: C:\Users\Administrator
:: 1. Verify C: auto-expanded from 25 GiB to ~40 GiB
wmic diskdrive get size
wmic logicaldisk get caption,size,freespace

:: 2. Verify VirtIO Guest Agent & Balloon Service are RUNNING
sc query QEMU-GA | findstr STATE
sc query BalloonService | findstr STATE

:: 3. Verify RDP is enabled (0x0) and Firewall rule is active
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections
netsh advfirewall firewall show rule group="Remote Desktop" | findstr /i "Rule Name Enabled"

:: 4. Verify outbound internet & DNS
ping -n 3 8.8.8.8
ping -n 3 google.com

```

* **Expected Output:**

  * `wmic diskdrive` $\approx$ `42944186880` bytes (40 GB) and `C:` $\approx$ `42842714112` bytes (\~39.9 GB).

  * Both `QEMU-GA` and `BalloonService` print `STATE : 4  RUNNING`.

  * `fDenyTSConnections` prints `0x0`, and Remote Desktop firewall rules show `Enabled: Yes`.

  * Both pings succeed with `0% loss`.

* **Unexpected Output & Fix (Real-World Issue We Solved):**

  * *Issue:* `ping 8.8.8.8` says `Destination host unreachable` or `ping google.com` fails, even though `ipconfig` shows a valid DHCP IP (e.g., `10.0.0.74`).

  * *Cause:* This is **NOT** a Windows image bug—your test private network (`demo-net`) shouldn’t have  OpenStack router attached (so gateway `10.0.0.1` doesn't exist) and/or no public DNS servers configured.

    ### Creating a new router on external net IF NEEDED.

  * *Fix If Needed (Live—No VM Reboot Needed):* Run on the OpenStack Controller if you want to create a New Router Otherwise Leave:

    ```
    # Where to run: OpenStack Controller (e.g., theserver1) | User: root (osp venv) | Path: /root
    openstack router create admin-router
    openstack router set --external-gateway Public1 admin-router
    openstack router add subnet admin-router <TEST_SUBNET_ID>
    openstack subnet set --dns-nameserver 8.8.8.8 --dns-nameserver 1.1.1.1 <TEST_SUBNET_ID>
    
    ```

    Then inside the Windows VM, run `ipconfig /renew` and `ping -n 3 google.com`—internet works immediately!

### **Step 6.2: Verify Remote Desktop (RDP) Over a Floating IP**

```
# Where to run: OpenStack Controller (e.g., theserver1) | User: root (osp venv) | Path: /root
# 1. Create a dedicated RDP security group (keeps 'default' clean)
openstack security group create win-rdp-test
openstack security group rule create --proto tcp --dst-port 3389 --remote-ip 0.0.0.0/0 win-rdp-test
openstack server add security group <TEST_VM_ID> win-rdp-test

# 2. Allocate & attach a Floating IP (specify --subnet if primary external subnet is full)
openstack floating ip create --subnet Public1-Subnet3 Public1
openstack server add floating ip <TEST_VM_ID> <FLOATING_IP>

```

Connect from your workstation using **Remmina** or **`xfreerdp`**:

```
# Where to run: Your Local Workstation | User: local user | Path: ~
xfreerdp /v:<FLOATING_IP> /u:Administrator /cert:ignore

```

* **Expected Output:** Windows Server 2022 desktop opens cleanly over RDP.

* **Unexpected Output & Fix:**

  * *Error:* `No more IP addresses available on network` when creating the Floating IP or setting the router gateway.

  * *Fix:* Run `openstack ip availability show Public1` to find a subnet with free capacity (e.g., `Public1-Subnet3`) and pass `--subnet Public1-Subnet3` explicitly.

## **10. Phase 7: Publish, Protect & Clean Up Everything**

Once all checks pass, publish the image to all projects, lock it against accidental deletion, and clean up all temporary staging files and test resources.

## If the Testing of the New Image is Done You can Follow these Steps :-

### **Step 7.1: Publish & Protect the Image in Glance**

```
# Where to run: OpenStack Controller (e.g., theserver1) | User: root (osp venv) | Path: /root
openstack image set --public --protected "Windows-Server-2022-Std-Eval-raw"

# Final sign-off check
openstack image show "Windows-Server-2022-Std-Eval-raw" \
  -c name -c status -c disk_format -c size -c min_disk -c min_ram -c visibility -c protected

```

* **Expected Output:** `status: active`, `disk_format: raw`, `size: 26843545600`, `visibility: public`, `protected: True`.

### **Step 7.2: Clean Up Temporary OpenStack Test Resources**

```
# Where to run: OpenStack Controller (e.g., theserver1) | User: root (osp venv) | Path: /root
# 1. Delete test VM
openstack server delete <TEST_VM_ID>

# 2. Release Floating IP & delete test security group (if created)
openstack floating ip delete <FLOATING_IP>
openstack security group delete win-rdp-test

# 3. Detach test subnet & delete temporary router (returns Public1 gateway IP to pool)
openstack router remove subnet admin-router <TEST_SUBNET_ID>
openstack router delete admin-router

```

### Step 7.3: Clean Up Local Staging Files and umount if needed for mounted Paths

```
# Where to run: OpenStack Controller (e.g., theserver1) | User: root | Path: /home/ubuntu
rm -fv /home/ubuntu/win2022-golden-25g.raw
df -h / /home/ubuntu

```

```
# Where to run: Jump/Management Host (e.g., management) | User: root | Path: /root
rm -fv /tmp/win2022-golden-25g.raw
df -h /tmp

```

* **Expected Output:** Staging `.raw` files are removed, 25 GiB of disk/RAM is reclaimed on each host, and `openstack image show "Windows-Server-2022-Std-Eval-raw"` confirms your Glance image in Ceph RBD remains `active`, `public`, and `protected`.
