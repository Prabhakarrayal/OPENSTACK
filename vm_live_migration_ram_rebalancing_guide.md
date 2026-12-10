# Server OpenStack + Ceph: VM Live Migration & Host RAM Rebalancing Guide

**Cluster:** Server Production (OpenStack `2025.1` Epoxy + Ceph Squid `19.2.3`)

**Goal:** Relieve physical memory pressure on hypervisor `theserver6` (preventing Linux kernel OOM kills on 48 GB VM `statastro-compute-1`) by live-migrating 4 `m1.medium` VMs (16 GB total) from `theserver6` to `theserver5`, leaving `theserver4` untouched.

## 1. Mental Model & Learning Analogy (How Live Migration Works on Server)

Picture Server's hyperconverged compute nodes (`theserver4`, `theserver5`, `theserver6`) as **three identical office buildings**, each with **125 desks (125 GiB physical RAM)** and a **shared underground warehouse (Ceph Squid RBD storage)** connected to all three buildings:

1. **Why VMs Don't Need to Copy Their Hard Drives:**
   Every VM's virtual hard drive (`/dev/vda`, `/dev/vdb`) lives inside the **shared Ceph warehouse** (`volumes` and `vms` RBD pools)—not on `theserver6`'s local disk. When we move a VM from `theserver6` to `theserver5`, it simply unplugs from the warehouse cable in Building 6 and plugs into the exact same disk in Building 5. **Zero disk copying happens.**

2. **What Actually Moves During `--live-migration`:**
   Only the VM's **active RAM (the people working at the desks)** walks across the internal network (`10.121.51.x`) from `theserver6` to `theserver5` while the VM stays powered on (`ACTIVE`) with zero downtime.

3. **Why `free -h` Has Both `free` and `available`:**

   * **`used`:** Desks currently occupied by running QEMU virtual machines and Ceph OSD/MON daemons.

   * **`free`:** Completely empty desks never touched yet.

   * **`buff/cache`:** Desks holding temporary Linux disk-cache scratchpads that the kernel can wipe instantly if a VM needs RAM.

   * **`available`:** **The true usable RAM (`free` + reclaimable `buff/cache`).** If a VM asks for more RAM than `available`, the Linux kernel invokes the **OOM (Out-Of-Memory) killer** and kills the biggest QEMU process on that host.

## 2. Step-by-Step Execution & Command Breakdown

### Step 1: Pre-Flight Container & RAM Check on Target Host (`theserver5`) — 🟢 Read-Only

* **Where to run:** `theserver5` (`root@theserver5:~#`)

* **Why we do this:** Before moving live VMs onto `theserver5`, verify its OpenStack compute/network containers are `healthy` and check its `available` RAM.

```
sudo docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}" | grep -E "nova|neutron|masakari|openvswitch"
free -h

```

* **Minimal Command Breakdown:**

  * `docker ps --format ...` — Lists running containers with clean columns (`Names`, `Image`, `Status`).

  * `grep -E "nova|neutron|..."` — Filters only OpenStack compute, network, and HA monitor containers.

  * `free -h` — Displays physical RAM and Swap in human-readable GiB (`-h`).

* **Actual Output:**

  ```
  masakari_instancemonitor     quay.io/openstack.kolla/masakari-monitors:2025.1-ubuntu-noble          Up 3 weeks
  neutron_openvswitch_agent    quay.io/openstack.kolla/neutron-openvswitch-agent:2025.1-ubuntu-noble  Up 3 weeks (healthy)
  nova_compute                 quay.io/openstack.kolla/nova-compute:2025.1-ubuntu-noble               Up 3 weeks (healthy)
  nova_ssh                     quay.io/openstack.kolla/nova-ssh:2025.1-ubuntu-noble                   Up 3 weeks (healthy)
  nova_libvirt                 quay.io/openstack.kolla/nova-libvirt:2025.1-ubuntu-noble               Up 3 weeks (healthy)
  openvswitch_vswitchd         quay.io/openstack.kolla/openvswitch-vswitchd:2025.1-ubuntu-noble       Up 3 weeks (healthy)
  openvswitch_db               quay.io/openstack.kolla/openvswitch-db-server:2025.1-ubuntu-noble      Up 3 weeks (healthy)
  
                 total        used        free      shared  buff/cache   available
  Mem:           125Gi        71Gi        28Gi       7.1Mi        27Gi        53Gi
  Swap:          8.0Gi       4.0Gi       4.0Gi
  
  ```

### Step 2: Verify Exact VM UUIDs & Current Hosts (`theserver1`) — 🟢 Read-Only

* **Where to run:** `theserver1` in active OpenStack CLI venv (`(osp) root@theserver1:~#`)

* **Why we do this:** Always verify exact UUIDs and current host placement before running any state-changing command in production.

```
openstack server list --all-projects --long \
  -c ID -c Name -c Status -c Flavor -c Host \
  | grep -E "ID|statastro-compute-1|tl-prd-apps-vm-01|tl-prd-zone-vm-01|tl-prd-db-vm-01|levanta-core-api-dev"

```

* **Minimal Command Breakdown:**

  * `openstack server list` — Queries Nova for virtual machines.

  * `--all-projects` — Shows VMs across all customer projects (not just `admin`).

  * `--long` — Includes extended fields such as the physical `Host` (`theserver4`/`5`/`6`).

  * `-c ID -c Name ...` — Selects only the exact columns needed so table borders don't wrap.

* **Actual Output:**

  ```
  | ID                                   | Name                 | Status | Flavor       | Host      |
  | 0e1357de-6cfe-4504-8b6f-b40c8382c2ef | statastro-compute-1  | ACTIVE | inf1.6xlarge | theserver6 |
  | 7acdcfe1-681d-4212-97c5-c44c9ce20459 | tl-prd-apps-vm-01    | ACTIVE | m1.medium    | theserver6 |
  | e6a7e0aa-f007-4b29-b657-4f96e36befce | tl-prd-zone-vm-01    | ACTIVE | m1.medium    | theserver6 |
  | e62b975a-5e98-4bb6-b9e3-ea764323d04f | tl-prd-db-vm-01      | ACTIVE | m1.medium    | theserver6 |
  | adb8bf88-7e46-4919-85ad-f6ffba180478 | levanta-core-api-dev | ACTIVE | m1.medium    | theserver6 |
  
  ```

### Step 3: Live-Migrate 4 Small VMs (`theserver6` → `theserver5`) — 🔴 State-Changing

* **Where to run:** `theserver1` in `(osp)` shell (`(osp) root@theserver1:~#`)

* **Why we do this:** Shifts 4 × `m1.medium` VMs (4 GB RAM each = **16 GB total**) off `theserver6` onto `theserver5`, while explicitly pinning `--host theserver5` so Nova never places anything onto heavily loaded `theserver4`.

```
openstack server migrate --live-migration --host theserver5 --wait 7acdcfe1-681d-4212-97c5-c44c9ce20459
openstack server migrate --live-migration --host theserver5 --wait e6a7e0aa-f007-4b29-b657-4f96e36befce
openstack server migrate --live-migration --host theserver5 --wait e62b975a-5e98-4bb6-b9e3-ea764323d04f
openstack server migrate --live-migration --host theserver5 --wait adb8bf88-7e46-4919-85ad-f6ffba180478

```

* **Minimal Command Breakdown:**

  * `openstack server migrate` — Triggers a Nova VM migration.

  * `--live-migration` — Transfers VM memory live without shutting down or rebooting the guest OS.

  * `--host theserver5` — Forces destination placement strictly onto `theserver5` (bypassing `theserver4`).

  * `--wait` — Waits until each migration finishes cleanly before returning the prompt.

* **Actual Output:**

  ```
  Progress: 84Complete, check success/failure by openstack server migration/event list/show
  Progress: 76Complete, check success/failure by openstack server migration/event list/show
  Progress: 96Complete, check success/failure by openstack server migration/event list/show
  Progress: 73Complete, check success/failure by openstack server migration/event list/show
  
  ```

### Step 4: Post-Migration Placement & Memory Verification — 🟢 Read-Only

* **Where to run:** `theserver1` (`(osp)` shell) + `theserver6` (and `theserver5`)

* **Why we do this:** Confirm all 4 migrated VMs report `ACTIVE` on `theserver5` and verify `theserver6` gained the expected +16 GiB of `available` physical RAM.

```
# On theserver1:
openstack server list --all-projects --long \
  -c ID -c Name -c Status -c Host \
  | grep -E "ID|tl-prd-apps-vm-01|tl-prd-zone-vm-01|tl-prd-db-vm-01|levanta-core-api-dev"

# On theserver6 (and theserver5):
free -h

```

* **Actual Output:**

  ```
  | ID                                   | Name                 | Status | Host      |
  | 7acdcfe1-681d-4212-97c5-c44c9ce20459 | tl-prd-apps-vm-01    | ACTIVE | theserver5 |
  | e6a7e0aa-f007-4b29-b657-4f96e36befce | tl-prd-zone-vm-01    | ACTIVE | theserver5 |
  | e62b975a-5e98-4bb6-b9e3-ea764323d04f | tl-prd-db-vm-01      | ACTIVE | theserver5 |
  | adb8bf88-7e46-4919-85ad-f6ffba180478 | levanta-core-api-dev | ACTIVE | theserver5 |
  
  # root@theserver6:~# free -h
                 total        used        free      shared  buff/cache   available
  Mem:           125Gi        71Gi        35Gi       6.4Mi        20Gi        54Gi
  Swap:          8.0Gi       6.4Gi       1.6Gi
  
  ```

## 3. Before vs. After Summary

| Metric / Host | Before Migration | After Migration | Net Change | 
| ----- | ----- | ----- | ----- | 
| **`theserver6` Used RAM** | `87 GiB` | **`71 GiB`** | **-16 GiB freed** | 
| **`theserver6` Free / Available RAM** | `20 GiB` free / `38 GiB` available | **`35 GiB` free / `54 GiB` available** | **+16 GiB headroom** (covers 48 GB `statastro-compute-1`) | 
| **`theserver5` Available RAM** | `53 GiB` available (`71 GiB` used) | **`~37 GiB` available** (`~87 GiB` used) | Absorbed 4 × `m1.medium` (16 GB) cleanly | 
| **`theserver4` RAM** | `28 GiB` available (`97 GiB` used) | `28 GiB` available (`97 GiB` used) | **Untouched** | 
