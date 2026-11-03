# OpenStack Deployment – Core Architecture, Services & Installation Workflow

**Learning Document | Production Infrastructure | OpenStack with Docker Containers**

---

## 1. Understanding Our OpenStack Deployment

In our company environment, OpenStack services are deployed inside Docker containers across three Virtual Machines (VMs) hosted on an underlying physical server.

Instead of installing every OpenStack service directly on the operating system, we use containerization to isolate and manage individual services.

### 1.1 High-Level Architecture

```text
                  PHYSICAL SERVER
             (CPU, RAM, Storage, Network)
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      +-------+      +-------+      +-------+
      | VM 1  |      | VM 2  |      | VM 3  |
      +-------+      +-------+      +-------+
          |              |              |
          v              v              v
      +-------+      +-------+      +-------+
      |Docker |      |Docker |      |Docker |
      +-------+      +-------+      +-------+
          |              |              |
          +--------------+--------------+
                         |
                         v
               OPENSTACK SERVICES
                         |
       +-----------------+------------------+
       |                 |                  |
       v                 v                  v
    Keystone           Nova              Neutron
    Glance             Cinder            Horizon
       |                 |                  |
       +-----------------+------------------+
                         |
                         v
              CLOUD INFRASTRUCTURE
```

**Important:** Three VMs do not automatically mean one controller, one compute and one storage node. Their actual roles depend on the deployment inventory and configuration.

---

## 2. Understanding the Deployment Technologies

Our deployment uses multiple technologies, each responsible for a different part of the process.

| Technology | Responsibility |
|---|---|
| OpenStack | Provides cloud infrastructure and services |
| Kolla | Provides containerized OpenStack services |
| Ansible | Automates configuration and deployment |
| Kolla-Ansible | Deploys and manages OpenStack services |
| Docker | Runs services inside containers |
| Linux | Provides the underlying operating system |

### 2.1 What is Kolla-Ansible?

Kolla-Ansible is a deployment tool used to deploy and manage OpenStack services inside containers.

It simplifies the deployment of multiple OpenStack services by automating their installation, configuration and management.

**How the components work together:**

- **Kolla:** Provides containerized OpenStack service images and configuration.
- **Ansible:** Executes automated deployment tasks across multiple servers.
- **Docker:** Runs the OpenStack services as containers.
- **OpenStack:** Provides the actual cloud computing platform.

> **Remember:** Kolla-Ansible automates the deployment process, while Docker runs the deployed services.

---

## 3. Core OpenStack Services

Before deploying OpenStack, we need to understand its main services and their responsibilities.

### 3.1 Infrastructure and Supporting Services

#### 1. RabbitMQ – Message Queue

**Purpose:** Enables communication between different OpenStack services.

OpenStack services frequently need to communicate with one another. RabbitMQ acts as a message broker that allows services to exchange messages asynchronously.

**Example:** Nova can send messages through RabbitMQ to coordinate operations with other Nova components.

#### 2. MariaDB – Database

**Purpose:** Stores persistent information required by OpenStack services.

It maintains information such as:
- Users and project-related records.
- Instance metadata.
- Networking information.
- Service-specific database records.

#### 3. Memcached – Caching

**Purpose:** Stores frequently accessed temporary data in memory.

It helps reduce repeated database queries and improves performance for components that use caching.

#### 4. HAProxy – Load Balancer

**Purpose:** Distributes incoming requests across available service endpoints or backend instances.

#### 5. Keepalived – High Availability

**Purpose:** Helps maintain a Virtual IP (VIP) across highly available nodes.

If one node becomes unavailable, the VIP can move to another eligible node.

#### 6. etcd – Distributed Key-Value Store

**Purpose:** Provides distributed coordination and state storage for components that use it.

---

### 3.2 Main OpenStack Services

| Service | Full Name / Purpose | Responsibility |
|---|---|---|
| Keystone | Identity Service | Authentication and authorization |
| Glance | Image Service | Manages VM images |
| Nova | Compute Service | Manages VM lifecycle |
| Neutron | Networking Service | Manages networks and connectivity |
| Cinder | Block Storage | Manages persistent volumes |
| Horizon | Dashboard | Web-based management interface |

#### Keystone – Identity Service

- Manages users, projects and roles.
- Authenticates users.
- Provides authorization.
- Maintains the service catalog.

**Example:** When we log in to Horizon, Keystone authenticates our credentials.

#### Glance – Image Service

- Manages virtual machine images.
- Stores image metadata.
- Makes images available for instance creation.

**Example:** Ubuntu 22.04 and Ubuntu 24.04 images.

#### Nova – Compute Service

- Creates virtual machines.
- Manages instance lifecycle.
- Coordinates compute operations.
- Communicates with hypervisors such as KVM.

**Example:** Creating, stopping, restarting and deleting an instance.

#### Neutron – Networking Service

- Creates networks and subnets.
- Manages routers.
- Manages ports.
- Handles security groups.
- Supports floating IPs.

**Example:** Assigning a private IP and floating IP to a virtual machine.

#### Cinder – Block Storage

- Creates persistent storage volumes.
- Attaches volumes to instances.
- Manages volume lifecycle.

**Example:** Creating a separate 50 GB volume and attaching it to a VM.

#### Horizon – Dashboard

- Provides a graphical web interface.
- Allows administrators and users to manage OpenStack resources.
- Communicates with OpenStack APIs.

**Example:** Creating an instance through the Horizon dashboard.

---

## 4. Additional Supporting Components

| Component | Responsibility |
|---|---|
| Open vSwitch | Provides virtual networking and switching |
| Ceph | Distributed storage system |
| Libvirt | Interfaces with virtualization technologies |
| KVM | Hardware-assisted virtualization |
| HAProxy | Load balancing |
| Keepalived | VIP failover |
| Memcached | Caching |
| etcd | Distributed coordination for components that use it |

**Note:** Not every deployment requires every component. The enabled services depend on the architecture and configuration.

---

## 5. OpenStack Deployment – Step-by-Step Workflow

The following is a general Kolla-Ansible deployment workflow.

### Step 1: Prepare the Three Virtual Machines

First, prepare the underlying infrastructure.

Tasks:

1. Install a supported Linux operating system.
2. Configure hostnames.
3. Configure static IP addresses.
4. Configure DNS and network connectivity.
5. Configure SSH access between the deployment machine and nodes.
6. Configure time synchronization.
7. Verify CPU, RAM and storage availability.

**Important checks:**

```bash
# Check operating system
cat /etc/os-release

# Check hostname
hostnamectl

# Check IP addresses
ip addr

# Check available memory
free -h

# Check disk space
df -h

# Check network connectivity
ping <other-node-ip>
```

### Step 2: Prepare the Deployment Machine

Select the machine from which we will execute the deployment.

Install the required tools:

- Python
- pip
- Ansible
- Kolla-Ansible
- Required Python dependencies

The deployment machine communicates with the three VMs and executes Ansible playbooks.

### Step 3: Configure Ansible Inventory

Ansible inventory defines which machines are part of the OpenStack deployment and their respective roles.

Example:

```ini
[control]
vm1
vm2

[compute]
vm2
vm3

[network]
vm1

[monitoring]
vm1
```

**Important:** This is only an illustrative inventory. We must use the actual architecture and role assignments from our company deployment.

### Step 4: Configure Kolla-Ansible

Kolla-Ansible maintains its deployment configuration under:

```text
/etc/kolla/
│
├── globals.yml
├── passwords.yml
├── admin-openrc.sh
│
└── config/
```

**Important configuration files:**

| File | Purpose |
|---|---|
| globals.yml | Main deployment configuration |
| passwords.yml | Service passwords |
| admin-openrc.sh | Administrative CLI environment |
| config/ | Additional service-specific configurations |

**globals.yml** contains important configuration such as:

- Network interfaces.
- Internal and external network configuration.
- Container image settings.
- Enabled OpenStack services.
- Deployment-specific options.

### Step 5: Bootstrap the Servers

Command:

```bash
kolla-ansible -i multinode bootstrap-servers
```

Purpose:

- Prepares the target servers.
- Configures required dependencies.
- Performs host-level preparation.

### Step 6: Run Pre-Deployment Checks

Command:

```bash
kolla-ansible -i multinode prechecks
```

Purpose:

- Checks node connectivity.
- Validates configuration.
- Verifies deployment prerequisites.
- Identifies potential issues before deployment.

### Step 7: Deploy OpenStack

Command:

```bash
kolla-ansible -i multinode deploy
```

This is the main deployment operation.

Kolla-Ansible:

1. Pulls the required container images.
2. Generates service configurations.
3. Creates and configures containers.
4. Configures service communication.
5. Starts the required OpenStack services.

### Step 8: Run Post-Deployment Tasks

Command:

```bash
kolla-ansible -i multinode post-deploy
```

Purpose:

- Performs post-deployment configuration.
- Generates the administrative OpenStack CLI environment file.

### Step 9: Verify the Deployment

Check running Docker containers:

```bash
docker ps
```

Load administrative credentials:

```bash
source /etc/kolla/admin-openrc.sh
```

Check OpenStack services:

```bash
openstack service list

openstack endpoint list

openstack compute service list
```

The expected result is that the deployed services and their endpoints are available and functioning.

---

## 6. How OpenStack Services Communicate

Let's understand what happens when we create a virtual machine through Horizon.

### Example: Creating an Ubuntu Virtual Machine

```text
                 USER
                   |
                   v
                HORIZON
                   |
                   v
                KEYSTONE
          Authentication and Access
                   |
                   v
                 NOVA
          Instance Creation Request
                   |
          +--------+---------+
          |                  |
          v                  v
       RABBITMQ            MARIADB
    Message Broker       Database
          |                  |
          +--------+---------+
                   |
          +--------+---------+
          |                  |
          v                  v
        GLANCE             NEUTRON
     VM Image             Networking
          |                  |
          +--------+---------+
                   |
                   v
              COMPUTE NODE
                   |
                   v
                  KVM
                   |
                   v
             RUNNING VM
```

**Simplified logical flow:** The actual internal communication is more complex and involves multiple Nova components, agents, API calls and asynchronous messages.

### Role of RabbitMQ and MariaDB

**RabbitMQ:**
- Carries messages between distributed service components.
- Supports asynchronous communication.
- Helps coordinate operations.

**MariaDB:**
- Stores persistent service information.
- Maintains database records.
- Allows services to retrieve and update their data.

> RabbitMQ is responsible for message communication, whereas MariaDB is responsible for persistent database storage. They perform different roles.

---

## 7. Practical Verification – Our Company Environment

Before assuming that our company followed this exact workflow, we should inspect the three VMs.

### Command 1: Check Operating System

```bash
cat /etc/os-release
```

### Command 2: Check Docker Version

```bash
docker --version
```

### Command 3: List Running Containers

```bash
docker ps
```

### Command 4: Check Kolla Configuration

```bash
ls -lah /etc/kolla/
```

### Command 5: Check Ansible Version

```bash
ansible --version
```

### Command 6: Check Kolla-Ansible Version

```bash
kolla-ansible --version
```

**Important:** Kolla-Ansible may be installed only on the deployment machine. Its absence from a controller or compute VM does not prove that Kolla-Ansible was not used.

### What We Need to Identify

| Verification | What We Want to Know |
|---|---|
| Docker containers | Which OpenStack services are running? |
| Hostnames | What are the three node names? |
| IP addresses | How are the nodes connected? |
| Kolla configuration | Is Kolla-Ansible being used? |
| Ansible inventory | Which roles are assigned to each VM? |
| RabbitMQ | Where is the message broker running? |
| MariaDB | Where is the database running? |
| Nova | Which nodes provide compute resources? |
| Neutron | How is networking distributed? |
| Ceph | Is distributed storage integrated? |

---

## 8. Important Concepts to Remember

| Concept | Meaning |
|---|---|
| Controller Node | Runs central OpenStack control services |
| Compute Node | Runs virtual machine workloads |
| Network Node | Handles networking functions, depending on architecture |
| Storage Node | Provides storage resources |
| Container | Isolated environment running an application or service |
| Message Queue | Enables asynchronous communication |
| Database | Stores persistent application information |
| API Endpoint | Entry point through which services are accessed |
| VIP | Virtual IP used for high availability |
| Hypervisor | Software responsible for running virtual machines |
| Kolla-Ansible | Automates OpenStack deployment and management |

---

## 9. Our Immediate Learning and Verification Plan

We should not start changing production configurations immediately. First, we need to understand the existing deployment.

- [ ] Identify all three VM hostnames.
- [ ] Record their IP addresses.
- [ ] Check Docker installation on each VM.
- [ ] Collect `docker ps` output from each VM.
- [ ] Identify RabbitMQ containers.
- [ ] Identify MariaDB containers.
- [ ] Identify Keystone, Nova and Neutron containers.
- [ ] Identify the deployment framework.
- [ ] Inspect the Ansible inventory.
- [ ] Understand the actual node roles.
- [ ] Confirm whether Ceph is integrated.

### Final Objective

By completing these checks, we should be able to explain:

1. How OpenStack was deployed in our company.
2. Why we use Docker containers.
3. Why RabbitMQ and MariaDB are required.
4. How the three VMs participate in the deployment.
5. How the main OpenStack services communicate.
6. How we verify whether the deployment is healthy.

---

**Learning Principle:** Understand the existing production architecture first, verify every component, and only then move towards deployment, configuration and troubleshooting.
