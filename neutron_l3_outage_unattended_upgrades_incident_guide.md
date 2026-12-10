# Server Production Incident Guide: `neutron-l3-agent` Outage & `unattended-upgrades`

**Cluster:** server Production (OpenStack `2025.1` Epoxy — Controllers `theserver1`–`3`, Computes `theserver4`–`6`, Staging/Deployer `dev-openstack`)

**Incident Window:** `2026-12-10` (`06:23` – `06:48 UTC`)

> ### ⚡ Quick Recall (Read This First!)
>
> * **Symptom:** All 3 `neutron-l3-agent`s (`theserver1`–`3`) showed `XXX` in OpenStack and `(unhealthy)` in Docker; **11 customer HA routers** lost Floating IP / external internet access.
>
> * **Root Cause:** Ubuntu `unattended-upgrades` auto-patched **`containerd`** (plus `libc6`/`dbus`), restarting the **Docker daemon** and bouncing all **74 Kolla containers** simultaneously—causing `neutron-l3-agent` to lose its AMQP connection to RabbitMQ (`10.121.51.33:5672`).
>
> * **Fix:** Confirmed RabbitMQ was up, then restarted **only** `neutron_l3_agent` (`sudo docker restart neutron_l3_agent`) one controller at a time.
>
> * **Golden Rule & Policy:** Never restart RabbitMQ to fix one stuck agent. Keep `unattended-upgrades` **enabled** for security patches, but force `needrestart` to **list-only (`'l'`)** so services never restart without an administrator.

**Confirmed Root Cause & Final Policy (Rahul Sir & Odil):**

* **Trigger:** An automatic security fix was applied to **`containerd`** (alongside `libc6`/`dbus`), which forced a restart of the **Docker daemon** and bounced all **74 Kolla containers** simultaneously.

* **Immediate Action:** All `unattended-upgrades` were temporarily disabled across `theserver1`–`6`, and controlled security patching was scheduled for **1:00 PM**.

* **Final Long-Term Plan:** Keep `unattended-upgrades` **enabled** so security patches are downloaded and installed automatically, while **disallowing automatic service/daemon restarts** so only an administrator restarts services during planned maintenance windows.

## 1. The Story Analogy: "The Airport Control Towers & The Walkie-Talkie Radio"

To picture what happened on server without getting lost in logs, imagine our OpenStack cloud as a busy **airport**:

* **`neutron-server` (Airport Headquarters):** The central brain that assigns Floating IPs (`165.99.104.x`) and manages routing rules.

* **`neutron-l3-agent` (The 3 Runway Traffic Controllers on `theserver1`, `theserver2`, `theserver3`):** The operators sitting inside the three control towers who run our **11 customer HA virtual routers** (`qrouter-*`) and handle external internet / Floating IP traffic.

* **RabbitMQ on Port `5672` (The Walkie-Talkie Radio Network):** The messaging bus that Headquarters and all three Control Towers use to talk to each other (`heartbeats` and `RPC` commands).

* **Ubuntu `unattended-upgrades` + `needrestart` (The Night Maintenance Crew):** An automatic background service that installs Ubuntu security updates and—unless restricted—restarts running daemons immediately.

### How the Domino Effect Happened (Confirmed Root Cause)

1. **06:23 – 06:28 UTC (Security Fix Applied to `containerd` & `libc6`/`dbus`):** Ubuntu's `unattended-upgrades` automatically applied a security fix for **`containerd`** (plus `libc6` and `dbus`) on `theserver1`–`3`.

2. **Docker Daemon & All 74 Kolla Units Restarted Simultaneously:** Updating `containerd` triggered a restart of the **Docker daemon (`containerd.service` / `docker.service`)** and all **74 Kolla systemd units** (`kolla-mariadb`, `kolla-rabbitmq`, `kolla-openvswitch`, `kolla-neutron_l3_agent`, etc.) at the exact same time—with **no startup ordering**.

3. **The Startup Race ("Walkie-Talkies Lost Signal"):**

   * `neutron-l3-agent` booted up *before* RabbitMQ (`10.121.51.33:5672`) had finished restarting and forming cluster quorum (`ECONNREFUSED` / `CONNECTION_FORCED`).

   * Even after RabbitMQ came back online, the three Runway Controllers' walkie-talkies remained disconnected from port `5672`.

   * Because Headquarters (`neutron-server`) stopped hearing *"radio checks"* (`heartbeats`) for more than 75 seconds, it marked all three towers **`XXX` (Offline)**—and Docker's watchdog (`healthcheck_port 'neutron-l3-agent ' 5672`) marked `neutron_l3_agent` as **`(unhealthy)`**.

4. **Customer Impact:** All **11 customer HA routers** (`057fe090...` through `f8f20381...`) got stuck, cutting off customer Floating IPs and external internet access until the `neutron_l3_agent` containers were restarted individually.

## 2. Key Terms & Production Concepts Explained Simply

| Term / Phrase | Plain-English Meaning | 
| ----- | ----- | 
| **`unattended-upgrades`** | Ubuntu's built-in background auto-updater that downloads and installs security/system packages automatically. | 
| **`containerd` & Docker Daemon** | `containerd` is the core container runtime engine underneath Docker. When `unattended-upgrades` patched `containerd`, it restarted the Docker daemon and bounced all 74 running Kolla containers at once. | 
| **`needrestart` (`$nrconf{restart}`)** | The Ubuntu hook (configured in `/etc/needrestart/needrestart.conf`) that inspects running processes after a library (`libc6`) or runtime (`containerd`) upgrade and decides whether to restart services **automatically (`'a'`)** or **only list them (`'l'`)** for an administrator to restart later. | 
| **`kolla-*-container.service`** | Systemd service wrappers (74 units on a controller) that start and supervise each Kolla Docker container (`kolla-rabbitmq`, `kolla-neutron_l3_agent`, etc.). | 
| **`healthcheck_port ... 5672`** | Docker's built-in health probe inside `neutron_l3_agent` that checks whether the agent has an active TCP socket connected to RabbitMQ port `5672`. | 
| **`dev-openstack` (Staging / Remote Control Node)** | Our 7th server on Proxmox used as the Kolla-Ansible deployer and staging environment—updates and patches are verified here first before touching production (`theserver1`–`6`). | 
| **Kernel / Library Drift** | What happens if servers go too long without updates—versions fall far behind, making future upgrades larger and harder to coordinate across nodes. | 
| **Hyperconverged Compute & Ceph (`theserver4`–`6`)** | Servers 4, 5, and 6 wear two hats at the same time: they run **OpenStack Compute VMs** (`nova_compute` / `libvirt`) *and* **Ceph Storage OSDs** (`ceph-osd`) on the same physical hosts. | 
| **Smallest Blast Radius First** | Production golden rule: restart **only** the single disconnected agent container (`docker restart neutron_l3_agent`), never the shared RabbitMQ message bus. | 
| **Zero-Downtime Rolling Maintenance** | Patching/restarting **control plane first** (`theserver1` → `theserver2` → `theserver3` one node at a time), then **hyperconverged compute + Ceph one node at a time** (`theserver4` → `theserver5` → `theserver6`) while live-migrating VMs off each host and verifying `ceph -s` remains `HEALTH_OK`. | 

## 3. Issue Investigation & Solution (Commands + Minimal Output)

### Step 1: Identify Unhealthy Agents in OpenStack & Docker (Read-Only)

Run on **`theserver1`** (`(osp)` shell):

🟢 **\[SAFE TO RUN — READ ONLY\]**

```
source /opt/osp/bin/activate
source /etc/kolla/admin-openrc.sh
openstack network agent list --agent-type l3
sudo docker ps --filter "name=neutron" --format "table {{.Names}}\t{{.Status}}"

```

**Minimal Output (During Outage):**

```
+--------------------------------------+------------+-----------+-------+-------+------------------+
| ID                                   | Agent Type | Host      | Alive | State | Binary           |
+--------------------------------------+------------+-----------+-------+-------+------------------+
| aad4be46-c03b-494c-804d-3479f29cfdfa | L3 agent   | theserver1 | XXX   | UP    | neutron-l3-agent |
| 9b3b99d6-a315-46c5-9746-75a37baaaaf4 | L3 agent   | theserver2 | XXX   | UP    | neutron-l3-agent |
| bbeea742-af91-4ec1-a650-01dd616c604c | L3 agent   | theserver3 | XXX   | UP    | neutron-l3-agent |
+--------------------------------------+------------+-----------+-------+-------+------------------+

NAMES                       STATUS
neutron_l3_agent            Up 13 minutes (unhealthy)
neutron_dhcp_agent          Up 13 minutes (healthy)
neutron_openvswitch_agent   Up 12 minutes (healthy)
neutron_server              Up 12 minutes (healthy)

```

### Step 2: Confirm Root Cause in Logs & Verify RabbitMQ Health (Read-Only)

> **Kolla Log Tip:** `sudo docker logs neutron_l3_agent` only prints container startup wrapper lines (`Running command: '/usr/local/bin/neutron-l3-agent-wrapper.sh'`). Kolla writes actual Python service logs and tracebacks to **`/var/log/kolla/neutron/neutron-l3-agent.log`** on the host!

Run on **`theserver1`**:

🟢 **\[SAFE TO RUN — READ ONLY\]**

```
# 1. Check the actual Kolla service log file for AMQP/RabbitMQ errors
sudo grep -E "ERROR|CONNECTION_FORCED|ECONNREFUSED" /var/log/kolla/neutron/neutron-l3-agent.log | tail -n 5

# 2. Check why Docker marked the container unhealthy (port 5672 check)
sudo docker inspect --format '{{json .Config.Healthcheck}}' neutron_l3_agent

# 3. Verify the RabbitMQ "walkie-talkie tower" itself is healthy before restarting any agent
sudo docker exec rabbitmq rabbitmq-diagnostics ping

```

**Minimal Output:**

```
2026-12-10 06:23:13.161 ERROR oslo.messaging._drivers.impl_rabbit ... AMQP server on 10.121.51.33:5672 is unreachable: (320) CONNECTION_FORCED - broker forced connection closure with reason 'shutdown'
2026-12-10 06:23:14.164 ERROR oslo.messaging._drivers.impl_rabbit ... AMQP server on 10.121.51.33:5672 is unreachable: [Errno 111] ECONNREFUSED

{"Test":["CMD-SHELL","healthcheck_port 'neutron-l3-agent ' 5672"],"Interval":30000000000,"Retries":3}

Ping succeeded

```

### Step 3: The Production Fix (Restart ONLY `neutron_l3_agent`)

> **Smallest Blast Radius Rule:** Never restart RabbitMQ (`rabbitmq`) when only one agent loses its connection—RabbitMQ is the central nervous system for the entire cloud. Once `rabbitmq-diagnostics ping` succeeds, restarting **only** `neutron_l3_agent` on each controller (`theserver1`, `theserver2`, `theserver3`) forces it to open a clean TCP socket to port `5672` without disrupting `nova`, `cinder`, or `openvswitch`.

🔴 **\[STATE-CHANGING — RUN ONE CONTROLLER AT A TIME\]**

```
# Run sequentially on theserver1, then theserver2, then theserver3:
sudo docker restart neutron_l3_agent

```

### Step 4: Verify Recovery (Read-Only)

Run on **`theserver1`** (`(osp)` shell) after \~60 seconds:

🟢 **\[SAFE TO RUN — READ ONLY\]**

```
openstack network agent list --agent-type l3
sudo docker ps --filter "name=neutron_l3_agent" --format "table {{.Names}}\t{{.Status}}"

```

**Minimal Output (Healthy):**

```
+--------------------------------------+------------+-----------+-------+-------+------------------+
| ID                                   | Agent Type | Host      | Alive | State | Binary           |
+--------------------------------------+------------+-----------+-------+-------+------------------+
| aad4be46-c03b-494c-804d-3479f29cfdfa | L3 agent   | theserver1 | :-)   | UP    | neutron-l3-agent |
| 9b3b99d6-a315-46c5-9746-75a37baaaaf4 | L3 agent   | theserver2 | :-)   | UP    | neutron-l3-agent |
| bbeea742-af91-4ec1-a650-01dd616c604c | L3 agent   | theserver3 | :-)   | UP    | neutron-l3-agent |
+--------------------------------------+------------+-----------+-------+-------+------------------+

NAMES              STATUS
neutron_l3_agent   Up 4 minutes (healthy)

```

## 4. Production Patching Policy (Final Plan)

### Why Our Hybrid Approach Gives the Best of Both Worlds

1. **Immediate Action (Done):** Temporarily disabled `unattended-upgrades` across `theserver1`–`6` and scheduled controlled security patching at **1:00 PM**.

2. **Final Long-Term Architecture:**

   * **Keep `unattended-upgrades` enabled** so Ubuntu automatically downloads and applies security patches on schedule—avoiding manual package hunting and **kernel/library drift**.

   * **Disallow automatic service/daemon restarts & automatic reboots** by configuring **`/etc/needrestart/needrestart.conf`** (or a drop-in under `/etc/needrestart/conf.d/`) with **`$nrconf{restart} = 'l';`** (list-only) and setting `Unattended-Upgrade::Automatic-Reboot "false"`.

   * **Administrator-Controlled Restarts in Planned Maintenance Windows:** Test on **`dev-openstack`** first, then apply pending daemon restarts on production using our **zero-downtime rolling maintenance** order:

     1. **Control plane first:** Restart services on `theserver1` → `theserver2` → `theserver3` **one node at a time** in dependency order (`MariaDB` → `RabbitMQ` → `APIs` → `Agents`).

     2. **Hyperconverged compute + Ceph one node at a time:** Live-migrate VMs off `theserver4` → `theserver5` → `theserver6` before restarting `docker`/`containerd` or rebooting each host, confirming `ceph -s` remains `HEALTH_OK` between every node.

### Configuration Reference for the Final Policy (`theserver1`–`6`)

1. **Allow `unattended-upgrades` without automatic reboots (`/etc/apt/apt.conf.d/50unattended-upgrades`):**

   ```
   Unattended-Upgrade::Automatic-Reboot "false";
   Unattended-Upgrade::Remove-Unused-Dependencies "true";
   
   ```

2. **Set `needrestart` to List-Only Mode (`/etc/needrestart/needrestart.conf` or `/etc/needrestart/conf.d/no-auto-restart.conf`) so services NEVER restart without an administrator:**

   ```
   # 'l' = list services needing restart only (never 'a' automatic)
   $nrconf{restart} = 'l';
   
   ```

3. **Check Which Services Need an Administrator Restart Later (Read-Only):**
   🟢 **\[SAFE TO RUN — READ ONLY\]**

   ```
   sudo needrestart -r l
   
   ```
