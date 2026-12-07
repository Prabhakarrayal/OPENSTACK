# OpenStack Global Read-Only Admin (`readonly-admin`) — Main Command Documentation

## 1. Overview & Role Summary

This guide documents the creation and configuration of a **Global Read-Only Admin** user (`readonly-admin`) on a Kolla-Ansible OpenStack deployment. The goal is to grant **100% read-only visibility** across every project, VM, network, volume, image, and physical node metric (hypervisors, compute/storage/network services) while enforcing **0% write, stop, update, or delete privileges**.

### Roles Served
| Role Name | Type | Scope | Purpose |
| :--- | :--- | :--- | :--- |
| **`reader`** | Built-in Keystone Role | `System: all` + All 7 Projects | Grants read-only inspection of project resources (VMs, networks, volumes, images) while blocking all write/delete actions (`HTTP 403`). |
| **`auditor`** | Custom Keystone Role | `admin` Project + Custom `policy.yaml` | Dedicated read-only admin role that unlocks node-wide administrative views (physical hypervisor CPU/RAM/disk, compute/volume/network services, user lists, and `--all-projects` VM listings) without exposing those views to regular project `reader` users. |

### Security Guarantee
* Every mutating OpenStack API (`create`, `set`, `update`, `stop`, `reboot`, `delete`) remains strictly locked to `role:admin` via OpenStack's built-in Policy-in-Code defaults.
* Any write attempt by `readonly-admin` is immediately rejected with **`ForbiddenException: 403`**.

---

## 2. Why CLI Is Required (Horizon GUI Limitations)

Creating a true Global Read-Only Admin cannot be completed through the Horizon Web UI alone:

| Task | Possible in Horizon GUI? | Notes |
| :--- | :--- | :--- |
| Create user (`readonly-admin`) | **Yes** | *Identity → Users → Create User* |
| Create custom role (`auditor`) | **Yes** | *Identity → Roles → Create Role* |
| Assign `reader` to all 7 projects | **Manual only** | Requires clicking through each project one by one; CLI loops through all projects in one command. |
| Grant `--system all` scope | **No** | Horizon only supports Project and Domain role assignments; System scope requires CLI/API. |
| Apply `policy.yaml` overrides & reconfigure containers | **No** | Backend `oslo.policy` files under `/etc/kolla/config/` and `kolla-ansible reconfigure` must be executed on the host via CLI. |

---

## 3. Main Command Documentation (Step-by-Step)

All commands below are executed on the Kolla-Ansible OpenStack host (`root@osp:~#`). Inline comments explicitly mark which steps **cannot be performed in Horizon**.

### Step 1: Activate OpenStack CLI & Load Admin Credentials
```bash
# [NOT POSSIBLE IN HORIZON] Horizon is a web UI; CLI requires activating the Python
# virtual environment and loading Kolla's admin credentials into the shell.
source /opt/osp/bin/activate
source /etc/kolla/admin-openrc.sh

# Verify all existing projects in the cluster
openstack project list
```

### Step 2: Create the Read-Only User & Custom `auditor` Role
```bash
# [POSSIBLE IN HORIZON: Identity -> Users -> Create User]
# Creates the standalone user account in the 'default' domain.
openstack user create \
  --domain default \
  --password 'ReadOnly@2026' \
  --enable \
  readonly-admin

# [POSSIBLE IN HORIZON: Identity -> Roles -> Create Role]
# Creates the dedicated 'auditor' role. Once created in Keystone, 'auditor'
# automatically appears in Horizon's Role dropdown for assigning to future users.
openstack role create auditor
```

### Step 3: Assign System Scope, `auditor` Role, and All-Project `reader` Access
```bash
# [NOT POSSIBLE IN HORIZON] Horizon has no UI option for System-scoped assignments.
# Grants global system-wide 'reader' scope across the cloud.
openstack role add \
  --user readonly-admin \
  --system all \
  reader

# [POSSIBLE IN HORIZON: Identity -> Projects -> admin -> Manage Members]
# Assigns the custom 'auditor' role on the 'admin' project for node-wide read access.
openstack role add \
  --user readonly-admin \
  --project admin \
  auditor

# [NOT POSSIBLE IN HORIZON IN ONE STEP] Loops through every project in the cluster
# (admin, service, test-aditya, test-prabhakar, test-jagbir, test-rohan, test-sweta)
# and assigns the 'reader' role automatically.
for proj in $(openstack project list -c ID -f value); do
  openstack role add --user readonly-admin --project "$proj" reader
done

# Verify all role assignments (System: all + all 7 projects + auditor role)
openstack role assignment list --user readonly-admin --names
```

### Step 4: Create Backend Read-Only `policy.yaml` Overrides
Modern OpenStack uses **Policy-in-Code**. These small override files unlock **only** read/list/show APIs for `role:auditor`; all omitted write/delete rules automatically fall back to strict `role:admin` enforcement.

```bash
# [NOT POSSIBLE IN HORIZON] Backend policy overrides must be placed in /etc/kolla/config/
# on the Kolla-Ansible host.
mkdir -p /etc/kolla/config/{nova,keystone,cinder,neutron,glance,placement,heat,horizon}

# 1. Nova: Hypervisors, compute services, aggregates, console logs, and --all-projects VMs
cat << 'EOF' > /etc/kolla/config/nova/policy.yaml
"os_compute_api:os-hypervisors:list": "role:admin or role:auditor"
"os_compute_api:os-hypervisors:list-detail": "role:admin or role:auditor"
"os_compute_api:os-hypervisors:show": "role:admin or role:auditor"
"os_compute_api:os-hypervisors:statistics": "role:admin or role:auditor"
"os_compute_api:os-hypervisors:uptime": "role:admin or role:auditor"
"os_compute_api:os-services:list": "role:admin or role:auditor"
"os_compute_api:servers:index:get_all_tenants": "role:admin or role:auditor"
"os_compute_api:servers:detail:get_all_tenants": "role:admin or role:auditor"
"os_compute_api:servers:show": "role:admin or role:auditor or project_id:%(project_id)s"
"os_compute_api:os-aggregates:index": "role:admin or role:auditor"
"os_compute_api:os-aggregates:show": "role:admin or role:auditor"
"os_compute_api:os-availability-zone:detail": "role:admin or role:auditor"
"os_compute_api:os-extended-server-attributes": "role:admin or role:auditor"
"os_compute_api:os-quota-sets:show": "role:admin or role:auditor or project_id:%(project_id)s"
"os_compute_api:os-quota-sets:detail": "role:admin or role:auditor or project_id:%(project_id)s"
"os_compute_api:os-server-diagnostics": "role:admin or role:auditor"
"os_compute_api:os-console-output": "role:admin or role:auditor or project_id:%(project_id)s"
EOF

# 2. Keystone: Users, groups, projects, domains, roles, assignments, services, and endpoints
cat << 'EOF' > /etc/kolla/config/keystone/policy.yaml
"identity:list_users": "role:admin or role:auditor"
"identity:get_user": "role:admin or role:auditor"
"identity:list_groups": "role:admin or role:auditor"
"identity:get_group": "role:admin or role:auditor"
"identity:list_projects": "role:admin or role:auditor"
"identity:get_project": "role:admin or role:auditor"
"identity:list_roles": "role:admin or role:auditor"
"identity:list_role_assignments": "role:admin or role:auditor"
"identity:list_domains": "role:admin or role:auditor"
"identity:list_services": "role:admin or role:auditor"
"identity:list_endpoints": "role:admin or role:auditor"
EOF

# 3. Cinder: Volume services, storage pool stats, snapshots, quotas, and all-project volumes
cat << 'EOF' > /etc/kolla/config/cinder/policy.yaml
"volume_extension:services:index": "role:admin or role:auditor"
"scheduler_extension:host_stats:get_pools": "role:admin or role:auditor"
"volume:get_all": "role:admin or role:auditor or project_id:%(project_id)s"
"volume:get": "role:admin or role:auditor or project_id:%(project_id)s"
"volume:get_all_snapshots": "role:admin or role:auditor or project_id:%(project_id)s"
"volume:get_snapshot": "role:admin or role:auditor or project_id:%(project_id)s"
"volume_extension:quotas:show": "role:admin or role:auditor or project_id:%(project_id)s"
EOF

# 4. Neutron: Network agents, networks, subnets, ports, routers, floating IPs, and SGs
cat << 'EOF' > /etc/kolla/config/neutron/policy.yaml
"get_agent": "role:admin or role:auditor"
"get_network": "role:admin or role:auditor or project_id:%(project_id)s"
"get_subnet": "role:admin or role:auditor or project_id:%(project_id)s"
"get_port": "role:admin or role:auditor or project_id:%(project_id)s"
"get_router": "role:admin or role:auditor or project_id:%(project_id)s"
"get_floatingip": "role:admin or role:auditor or project_id:%(project_id)s"
"get_security_group": "role:admin or role:auditor or project_id:%(project_id)s"
"get_security_group_rule": "role:admin or role:auditor or project_id:%(project_id)s"
"get_quota": "role:admin or role:auditor or project_id:%(project_id)s"
EOF

# 5. Glance: All OS images across all projects
cat << 'EOF' > /etc/kolla/config/glance/policy.yaml
"get_images": "role:admin or role:auditor"
"get_image": "role:admin or role:auditor"
"get_members": "role:admin or role:auditor"
EOF

# 6. Placement: Physical node resource providers, inventories, and allocations
cat << 'EOF' > /etc/kolla/config/placement/policy.yaml
"placement:resource_providers:list": "role:admin or role:auditor"
"placement:resource_providers:show": "role:admin or role:auditor"
"placement:resource_providers:inventories:list": "role:admin or role:auditor"
"placement:resource_providers:usages": "role:admin or role:auditor"
"placement:resource_providers:allocations:list": "role:admin or role:auditor"
EOF

# 7. Heat: Orchestration stacks across all projects
cat << 'EOF' > /etc/kolla/config/heat/policy.yaml
"stacks:global_index": "role:admin or role:auditor"
"stacks:index": "role:admin or role:auditor or project_id:%(project_id)s"
"stacks:show": "role:admin or role:auditor or project_id:%(project_id)s"
"stacks:detail": "role:admin or role:auditor or project_id:%(project_id)s"
EOF
```

---

## 4. Verification: Read-Only Access vs. Blocked Write Access

After applying the policies (see Section 5 below), switch your shell environment to `readonly-admin` and verify that all reads succeed while all writes fail with `HTTP 403 Forbidden`:

```bash
# [NOT POSSIBLE IN HORIZON] Clears conflicting admin environment variables and tests
# API-level RBAC enforcement directly via OpenStack CLI.
unset OS_SYSTEM_SCOPE OS_TENANT_NAME
export OS_USERNAME=readonly-admin
export OS_PASSWORD='ReadOnly@2026'
export OS_PROJECT_NAME=admin
export OS_PROJECT_DOMAIN_NAME=Default

# --- READ TESTS (ALL MUST SUCCEED) ---
openstack token issue
openstack hypervisor list --long
openstack compute service list
openstack network agent list
openstack volume service list
openstack user list
openstack project list
openstack server list --all-projects
openstack image list

# --- WRITE TESTS (ALL MUST FAIL WITH HTTP 403 FORBIDDEN) ---
openstack server stop test
openstack server delete test
openstack project create should-fail-test
openstack network create should-fail-net
```

---

## 5. Horizon Role Integration File (Make `auditor` Selectable & Active in Horizon)

To ensure that any admin can select **`auditor`** from the Horizon GUI dropdown for future users—and that Horizon properly renders the read-only **Admin** panels (Hypervisors, System Information, All Instances, Networks, Volumes, Identity) with all write actions blocked—create and run the following integration script on the Kolla-Ansible host.

### Script: `/root/setup_horizon_auditor_role.sh`
```bash
#!/bin/bash
# File: /root/setup_horizon_auditor_role.sh
# Purpose: Mirrors backend read-only policy.yaml files into Horizon, registers
#          /etc/kolla/config/horizon/custom_local_settings, and pushes all policies
#          live via kolla-ansible reconfigure so the 'auditor' role is selectable
#          and fully functional in the Horizon Web UI for any future user.

set -e

# 1. Ensure Horizon custom config directory exists
mkdir -p /etc/kolla/config/horizon

# 2. Mirror backend read-only policy.yaml rules into Horizon
cp /etc/kolla/config/nova/policy.yaml     /etc/kolla/config/horizon/nova_policy.yaml
cp /etc/kolla/config/keystone/policy.yaml /etc/kolla/config/horizon/keystone_policy.yaml
cp /etc/kolla/config/cinder/policy.yaml   /etc/kolla/config/horizon/cinder_policy.yaml
cp /etc/kolla/config/neutron/policy.yaml  /etc/kolla/config/horizon/neutron_policy.yaml
cp /etc/kolla/config/glance/policy.yaml   /etc/kolla/config/horizon/glance_policy.yaml

# 3. Create Horizon's custom_local_settings file so Horizon loads the YAML policy overrides
cat << 'EOF' > /etc/kolla/config/horizon/custom_local_settings
# Custom Horizon settings for Global Read-Only Auditor ('auditor') role
POLICY_FILES_PATH = '/etc/openstack-dashboard'
POLICY_FILES = {
    'identity': 'keystone_policy.yaml',
    'compute': 'nova_policy.yaml',
    'volume': 'cinder_policy.yaml',
    'network': 'neutron_policy.yaml',
    'image': 'glance_policy.yaml',
}
EOF

# 4. Push all backend + Horizon policy files into the running Kolla containers
# [NOT POSSIBLE IN HORIZON] Must be executed via kolla-ansible CLI on the host.
source /opt/osp/bin/activate
INV=$(find /etc/kolla /root /opt/osp -maxdepth 5 -name "all-in-one" 2>/dev/null | head -n 1)
echo "Applying policy overrides using inventory: $INV"
kolla-ansible reconfigure -i "$INV" --tags keystone,nova,cinder,neutron,glance,placement,heat,horizon

echo "Done! The 'auditor' role is now selectable and active in Horizon."
```

### How to Assign This Read-Only Role to Any Future User in Horizon
Once `/root/setup_horizon_auditor_role.sh` finishes (`failed=0`), any administrator can grant full read-only access to a new user directly from the **Horizon Web UI**:
1. Log into Horizon as **`admin`**.
2. Navigate to **Identity → Users → Create User** (or **Identity → Projects → `admin` → Manage Members**).
3. Select **`auditor`** from the **Role** dropdown (and optionally **`reader`** on any specific tenant projects) and click **Save**.
4. The new user can immediately log into Horizon and inspect every resource across the node with zero ability to create, stop, edit, or delete anything.