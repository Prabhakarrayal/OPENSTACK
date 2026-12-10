# OpenStack Deployment – Core Architecture, Services & Installation Workflow (OurServer Production)

**Learning & Architecture Document | Production Infrastructure | OpenStack `2025.1` (Epoxy) + Docker + Ceph Squid**

---

## 1. Understanding Our OpenStack Deployment

In our **OurServer** production environment, OpenStack services are deployed inside **Docker containers** managed by **Kolla-Ansible** across **6 dedicated servers**, supported by a **OurServer Management (Proxmox)** host that runs our deployment and infrastructure VMs.

Instead of installing every OpenStack service directly onto the host operating system, we use containerization to isolate, manage, and upgrade individual services cleanly.

### 1.1 High-Level OurServer Architecture

```text
                OurServer MANAGEMENT SERVER (Proxmox)
      [ dev-openstack (VMID 107) | Billing | DNS | OpenVPN | Nexus ]
                                |
                    (Kolla-Ansible Deployment)
                                |
        +-----------------------+-----------------------+
        |                                               |
        v                                               v
+-------------------------------------+   +---------------------------------------+
|  OPENSTACK CONTROL & NETWORK PLANE  |   |  HYPERCONVERGED COMPUTE + CEPH LAYER  |
|   TheOurServer1 | TheOurServer2 | TheOurServer3 |   |    TheOurServer4 | TheOurServer5 | TheOurServer6  |
+-------------------------------------+   +---------------------------------------+
|  Docker (Kolla-Ansible Managed)     |   |  Docker (Kolla-Ansible + cephadm)     |
|  - Keystone, Glance, Horizon        |   |  - OpenStack: nova_compute (KVM),     |
|  - Nova API / Scheduler / Conductor |   |    nova_libvirt, OVS, Masakari        |
|  - Neutron Server / L3 / DHCP / OVS |   |  - Ceph Squid (19.2.3):               |
|  - Cinder API / Volume, Trove,      |   |    3 MONs, 3 MGRs, 3 RGWs,            |
|    Octavia, Magnum, Heat, Barbican  |   |    6 SSD OSDs (osd.0 – osd.5)         |
|  - MariaDB Galera + ProxySQL        |   |                                       |
|  - RabbitMQ, Memcached, HAProxy,    |   |  * Hosts live customer VMs & all      |
|    Keepalived (VIP: 10.xx.xx.xx)   |   |    persistent Ceph RBD storage pools  |
+-------------------------------------+   +---------------------------------------+
```

**Important Role Boundary:**
* **`TheOurServer1`, `TheOurServer2`, `TheOurServer3` (The Brain):** Run OpenStack control-plane APIs, databases, message queues, and HA virtual routers. They host **zero customer VMs** and **zero Ceph OSDs**. They back each other up via Keepalived VIP (`10.xx.xx.xx`).
* **`TheOurServer4`, `TheOurServer5`, `TheOurServer6` (The Muscle + Warehouse):** Hyperconverged servers running both **OpenStack Compute** (KVM/libvirt) and **Ceph Storage** (`cephadm`). They back each other up via VM live-migration / Masakari and 3-way Ceph data replication.

---

## 2. Understanding the Deployment Technologies (Verified Stack)

Our deployment combines multiple technologies, each responsible for a distinct layer of the cloud:

| Technology | Verified Version / Details on OurServer | Responsibility |
| :--- | :--- | :--- |
| **Linux (Host OS)** | Ubuntu `24.04.2` / `24.04.4 LTS` (Noble) | Underlying operating system on `TheOurServer1`–`6` |
| **Docker** | Docker `29.4.0` (`docker-ce` + `containerd`) | Runs OpenStack and Ceph services inside isolated containers |
| **OpenStack** | `2025.1` (Epoxy, `2025.1-ubuntu-noble` tags) | Provides the cloud infrastructure and APIs (Region: `in-north-1`, AZ: `in-north-az1`) |
| **Kolla** | Containerized OpenStack images & configs | Supplies pre-built OpenStack service images and config templates |
| **Ansible** | Automation engine | Executes automated deployment tasks across all 6 servers |
| **Kolla-Ansible** | Orchestrator (run from `dev-openstack`) | Deploys, configures, and upgrades OpenStack containers |
| **Ceph (`cephadm`)** | Ceph Squid `19.2.3` (`ceph orch`) | Containerized distributed block (`RBD`) and object (`RGW`) storage on `TheOurServer4`–`6` |

### 2.1 How Kolla-Ansible & `cephadm` Work Together

* **Kolla-Ansible** automates the deployment and configuration of all **OpenStack** containers across `TheOurServer1`–`6`.
* **`cephadm` (`ceph orch`)** automates the deployment and lifecycle of all **Ceph** containers (MON, MGR, RGW, OSDs) across `TheOurServer4`–`6` (with `TheOurServer4` holding the `_admin` label and `ceph-common` CLI).
* **Docker** runs the deployed containers on every host.

> **Remember:** Kolla-Ansible manages OpenStack containers, `cephadm` manages Ceph containers, and Docker is the engine running both.

---

## 3. Core & Extended OpenStack Services on OurServer

### 3.1 Infrastructure and Supporting Services (`TheOurServer1`–`3`)

1. **RabbitMQ (Port `5672`) – Message Queue:** Enables asynchronous RPC communication and agent heartbeats between OpenStack services (for example, `neutron-server` talking to `neutron-l3-agent`, or `nova-api` talking to `nova-compute`).
2. **MariaDB Galera + ProxySQL – Database:** Stores persistent cloud state (users, projects, VM metadata, networks, volume records) replicated across all three controllers.
3. **Memcached – Caching:** Stores frequently accessed temporary tokens and data in RAM to reduce database load.
4. **HAProxy – Load Balancer:** Distributes incoming API requests across backend controller containers (Internal VIP `http://10.xx.xx.xx:<port>`, Public `https://api.TheOurServer.com:<port>`).
5. **Keepalived – High Availability:** Maintains the shared Virtual IP (`10.xx.xx.xx`) across `TheOurServer1`–`3` and handles active/standby failover for Neutron HA routers.

### 3.2 Core OpenStack Services

| Service | Full Name / Purpose | Responsibility on OurServer |
| :--- | :--- | :--- |
| **Keystone** | Identity Service | Authentication, authorization, domains/projects, and the service catalog |
| **Glance** | Image Service | Stores VM OS images (`qcow2` and Ceph-optimized `raw`) in Ceph's `images` pool |
| **Nova** | Compute Service | Manages VM lifecycle on `TheOurServer4`–`6` via KVM/libvirt (ephemeral disks in Ceph's `vms` pool) |
| **Placement** | Resource Tracker | Tracks available vCPU, RAM, and disk capacity across compute nodes |
| **Neutron** | Networking Service | Manages external `Public1` network, tenant VXLANs, Security Groups, Floating IPs, and HA routers |
| **Cinder** | Block Storage | Manages persistent RBD volumes (`SSD-GP1` / `rbd-1`) in Ceph's `volumes` pool (`cinder-ha-cluster@rbd-1`) |
| **Horizon** | Dashboard | Web-based management interface (alongside OurServer Cloud Console) |

### 3.3 Extended Production Services Running on OurServer

In addition to the core 6 services, OurServer runs several enterprise OpenStack services:
* **Octavia (LBaaS):** Provisions HAProxy Load Balancer VMs (`amphora-*`) on `lb-mgmt-net`.
* **Trove (DBaaS):** Provisions managed MySQL/MariaDB database VMs on `DBaaS-Net` (using custom local images `OurServer-trove-*:patched-mysql84-v1`).
* **Magnum:** Container / Kubernetes cluster orchestration (using `K8S-Network`).
* **Masakari:** Instance High Availability (monitors `TheOurServer4`–`6` and evacuates VMs if a compute host fails).
* **Heat, Barbican & Aodh:** Orchestration templates, secrets/key management, and telemetry alarming.

---

## 4. Storage & Networking Architecture (Verified OurServer Layout)

| Component | Verified OurServer Configuration |
| :--- | :--- |
| **Ceph Storage (`TheOurServer4`–`6`)** | Ceph Squid `19.2.3` (`HEALTH_OK`), 3 MONs, 1 Active MGR (`TheOurServer4`) + 2 Standbys, 3 RGWs (port `6780`), 6 SSD OSDs (`osd.0`–`osd.5` on `/dev/sda` & `/dev/sdc`), 3-way replication |
| **OpenStack ↔ Ceph Pools** | `volumes` (Cinder `SSD-GP1`), `images` (Glance), `vms` (Nova `images_type = rbd`) |
| **External Network (`Public1`)** | Flat external provider network with two public subnets: `Public1-Subnet1` (`165.99.xx.xx/xx`) and `Public1-Subnet2` (`165.99.xx.xx/xx`) |
| **Virtual Networking (OVS)** | Open vSwitch (`br-int`, `br-tun`) with VXLAN tenant overlays, Linux Bridge (`qbr*`) hybrid Security Group firewalls, and centralized HA VRRP routers (`qrouter-*`) on `TheOurServer1`–`3` |
| **Virtualization (`TheOurServer4`–`6`)** | KVM + QEMU managed by `nova_libvirt` (`virsh`) |

---

## 5. OpenStack Deployment – Step-by-Step Workflow (Kolla-Ansible)

This is the standard Kolla-Ansible deployment workflow used to build and manage our cluster from the deployment VM (**`dev-openstack`** on OurServer Management Proxmox):

### Step 1: Prepare the Target Servers (`TheOurServer1`–`6`)
1. Install Ubuntu `24.04 LTS`, set hostnames (`TheOurServer1`–`6`), configure static IPs, DNS, SSH access, and Chrony time sync.
2. Verify resources (`cat /etc/os-release`, `hostnamectl`, `ip addr`, `free -h`, `df -h`).

### Step 2: Prepare the Deployment Machine (`dev-openstack`)
Install Python, `pip`, `ansible`, and `kolla-ansible` inside a dedicated virtual environment on the deployment VM so it can orchestrate all 6 servers over SSH.

### Step 3: Configure Ansible Inventory (`multinode`)
The Ansible inventory maps each OurServer server to its exact role:

```ini
[control]
TheOurServer1
TheOurServer2
TheOurServer3

[network]
TheOurServer1
TheOurServer2
TheOurServer3

[compute]
TheOurServer4
TheOurServer5
TheOurServer6

# [Note: Exact [storage] and [monitoring] groups to be verified in /etc/kolla/multinode on dev-openstack]
```

### Step 4: Configure Kolla-Ansible (`/etc/kolla/`)

```text
/etc/kolla/
├── globals.yml        # Main deployment config (release, VIPs, interfaces, enabled services)
├── passwords.yml      # Auto-generated service credentials
├── admin-openrc.sh    # Admin OpenStack CLI environment file
└── config/            # Service-specific overrides (e.g., Ceph keyrings, nova-compute.conf)
```

### Step 5–8: Bootstrap, Prechecks, Deploy & Post-Deploy

```bash
# 1. Prepare host OS dependencies and Docker on all 6 nodes
kolla-ansible -i multinode bootstrap-servers

# 2. Validate network, ports, VIPs, and prerequisites (read-only check)
kolla-ansible -i multinode prechecks

# 3. Pull container images, render configs, and start all OpenStack containers
kolla-ansible -i multinode deploy

# 4. Generate admin-openrc.sh for CLI access
kolla-ansible -i multinode post-deploy
```

### Step 9: Verify the Deployment (On `TheOurServer1`)

```bash
source /opt/osp/bin/activate
source /etc/kolla/admin-openrc.sh
openstack compute service list
openstack network agent list
openstack volume service list
```

---

## 6. How OpenStack Services Communicate

### Example: Creating an Ubuntu Virtual Machine on OurServer

```text
                 USER (Horizon / OurServer Console / CLI)
                                  |
                                  v
                       KEYSTONE (Auth & Token)
                                  |
                                  v
                      NOVA (Instance Request)
                                  |
                  +---------------+---------------+
                  |                               |
                  v                               v
        RABBITMQ (Port 5672)             MARIADB + PROXYSQL
      (Async RPC & Heartbeats)          (Persistent DB State)
                  |                               |
                  +---------------+---------------+
                                  |
          +-----------------------+-----------------------+
          |                       |                       |
          v                       v                       v
       GLANCE                  CINDER                  NEUTRON
   (OS Image in Ceph)     (SSD-GP1 RBD Disk)    (VXLAN + HA Router + FIP)
          |                       |                       |
          +-----------------------+-----------------------+
                                  |
                                  v
                 COMPUTE NODE (TheOurServer4 / 5 / 6)
                     nova_libvirt -> KVM/QEMU
                                  |
                                  v
                            RUNNING VM
```

> **Key Distinction:** **RabbitMQ** is the live walkie-talkie network carrying RPC commands and agent heartbeats (if an agent drops port `5672`, OpenStack marks it `XXX`), whereas **MariaDB** is the permanent filing cabinet storing database records.

---

## 7. Practical Read-Only Verification – OurServer Production

Use these **100% read-only** commands to inspect the live OurServer cluster safely:

### On Controller 1 (`TheOurServer1`)
```bash
# 1. Check OS & Docker version
cat /etc/os-release | grep PRETTY_NAME && sudo docker --version

# 2. Check running OpenStack containers & health
sudo docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}"

# 3. Check OpenStack control plane, network agents, and storage services
source /opt/osp/bin/activate && source /etc/kolla/admin-openrc.sh
openstack compute service list
openstack network agent list
openstack volume service list
```

### On Compute + Ceph Admin Node (`TheOurServer4`)
```bash
# 1. Check Ceph cluster health & OSD status
sudo ceph -s && sudo ceph orch host ls

# 2. Check running Compute & Ceph containers
sudo docker ps --format "table {{.Names}}\t{{.Status}}"
```

### On OurServer Management Deployer (`dev-openstack` — Pending Verification)
```bash
# Check Kolla-Ansible version, inventory, and globals.yml
kolla-ansible --version
grep -Ev '^\s*#|^\s*$' /etc/kolla/globals.yml
```

---

## 8. Important Concepts to Remember

| Concept | Meaning |
| :--- | :--- |
| **Controller Node (`TheOurServer1`–`3`)** | Runs central OpenStack APIs, databases, RabbitMQ, and HA virtual routers |
| **Hyperconverged Node (`TheOurServer4`–`6`)** | Runs both OpenStack Compute (`nova_compute` / KVM) and Ceph Storage (`ceph-osd`) on the same physical server |
| **Kolla-Ansible** | Automates OpenStack container deployment, configuration, and rolling upgrades |
| **`cephadm` (`ceph orch`)** | Ceph's built-in container orchestrator running inside `ceph-mgr` |
| **VIP (`10.xx.xx.xx`)** | Virtual IP managed by Keepalived for High Availability across controllers |
| **HA Router (`qrouter-*`)** | Active/standby virtual router using Keepalived/VRRP across `TheOurServer1`–`3` |
| **RBD (`SSD-GP1`)** | Ceph RADOS Block Device — network-attached virtual hard drives for VMs |

---

## 9. OurServer Verification & Documentation Tracker

- [x] Identify all 6 production hostnames (`TheOurServer1`–`6`) and OurServer Management Proxmox host.
- [x] Confirm OS (`Ubuntu 24.04 LTS`), Docker (`29.4.0`), OpenStack (`2025.1` Epoxy), and Ceph (`19.2.3` Squid).
- [x] Verify RabbitMQ, MariaDB + ProxySQL, HAProxy, Keepalived, and all core/extended OpenStack containers on `TheOurServer1`–`3`.
- [x] Verify hyperconverged Compute (`nova_compute` / `nova_libvirt` / OVS) and Ceph (3 MONs, 3 MGRs, 3 RGWs, 6 SSD OSDs) on `TheOurServer4`–`6`.
- [x] Verify external IP pools (`Public1-Subnet1` & `Public1-Subnet2`) and Neutron HA router topology.
- [ ] Verify exact `kolla-ansible` version, `/etc/kolla/multinode`, and `/etc/kolla/globals.yml` inside `dev-openstack` (VMID `107`).
