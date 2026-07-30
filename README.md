# Ansible & Docker Hands-On Lab

An interactive, containerized lab environment for learning **Ansible** configuration management and **Docker** orchestration. This lab provisions an Ansible Control Node and multiple managed client nodes using Docker Compose, allowing you to test playbooks, inventory files, and ad-hoc commands without needing external virtual machines or cloud resources.

---

## 📐 Architecture Overview

```
                      +-----------------------------+
                      |       Docker Engine         |
                      |  (Bridge: ansible_network)  |
                      +--------------+--------------+
                                     |
           +-------------------------+-------------------------+
           |                         |                         |
+----------v----------+   +----------v----------+   +----------v----------+
|  ansible-control    |   |       client1       |   |       client2       |
| (Control Node)      |   |   (Managed Node)    |   |   (Managed Node)    |
| - Ansible CLI       |==>| - OpenSSH Server    |   | - OpenSSH Server    |
| - SSH Client        |   | - Python 3          |   | - Python 3          |
| - Mounted Playbooks |   +---------------------+   +---------------------+
+---------------------+
```

- **Ansible Control Node (`ansible-control`)**: Runs Ansible tools and initiates SSH connections to managed nodes.
- **Client Nodes (`client1`, `client2`)**: Simulated target servers configured with SSH daemon and Python 3.
- **Docker Bridge Network (`ansible_network`)**: Provides isolated inter-container communication and automatic DNS resolution by container name.

---

## ⚡ Quick Start Guide

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/macOS) or Docker Engine + Docker Compose (Linux).

### Step 1: Launch the Lab Environment
From the project root directory, build and start all containers in detached mode:

```bash
docker compose up -d --build
```

### Step 2: Access the Ansible Control Node
Open a shell inside the control node container:

```bash
docker exec -it ansible_control_container bash
```

### Step 3: Test Connectivity (Ansible Ping)
Inside the container, run an ad-hoc Ansible ping command against all client nodes using the inventory file:

```bash
ansible clients -i playbooks/inventory.ini -m ping
```

*Expected Output:*
```json
client1 | SUCCESS => {
    "ansible_facts": { "discovered_interpreter_python": "/usr/bin/python3" },
    "changed": false,
    "ping": "pong"
}
client2 | SUCCESS => {
    "ansible_facts": { "discovered_interpreter_python": "/usr/bin/python3" },
    "changed": false,
    "ping": "pong"
}
```

### Step 4: Run the Setup Playbook
Execute the sample playbook to install packages on all managed nodes:

```bash
ansible-playbook -i playbooks/inventory.ini playbooks/setup.yml
```

### Step 5: Clean Up
To stop and remove containers and networks when finished:

```bash
docker compose down
```

---

## 📚 Learning Modules & Code Walkthrough

This repository is structured as a step-by-step learning guide. Each file demonstrates core concepts in Docker and Ansible.

---

### Module 1: `Dockerfile.ansible` (The Control Node)

The Ansible Control Node is where playbooks are written and executed. Ansible is agentless, meaning no software needs to be installed on target nodes except SSH and Python, but the Control Node requires Ansible and network utilities.

```dockerfile
FROM ubuntu:22.04

# Install Ansible and SSH client
RUN apt-get update && apt-get install -y ansible openssh-client iputils-ping sshpass curl

# Set up a working directory for Ansible playbooks
WORKDIR /ansible

# Keep the container running in the background
CMD ["tail", "-f", "/dev/null"]
```

#### Key Concepts Explained:

1. **`FROM ubuntu:22.04`**  
   - Specifies Ubuntu 22.04 LTS as the base OS image.
2. **`RUN apt-get update && ...`**  
   - Installs **Ansible** (the execution engine), **openssh-client** (for SSH connectivity), **`sshpass`** (allows passing SSH passwords non-interactively in lab environments), and diagnostic tools (**iputils-ping**, **curl**).
3. **`WORKDIR /ansible`**  
   - Sets the default directory for commands executed inside this container.
4. **`CMD ["tail", "-f", "/dev/null"]`**  
   - A standard Docker technique to keep a background worker container alive continuously without exiting.

---

### Module 2: `Dockerfile.client` (The Managed Nodes)

Managed nodes represent remote servers that Ansible configures. Because Ansible uses SSH and Python under the hood, managed nodes must have SSH enabled and Python 3 installed.

```dockerfile
FROM ubuntu:22.04

# Install SSH and Python (Python is required for Ansible modules to execute)
RUN apt-get update && apt-get install -y openssh-server python3 && mkdir /var/run/sshd

# Set root password to "password" for SSH login
RUN echo 'root:password' | chpasswd

# Allow root login via SSH
RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

# Expose SSH port
EXPOSE 22

# Start the SSH Daemon
CMD ["/usr/sbin/sshd", "-D"]
```

#### Key Concepts Explained:

1. **Agentless Architecture Requirement (`python3` + `openssh-server`)**  
   - Ansible transfers Python script modules over SSH to remote targets and executes them. Python 3 is required on target hosts for standard modules (like `apt`, `copy`, `service`).
2. **SSH Configuration (`sed` script)**  
   - Modifies `sshd_config` to permit SSH login as `root` for demonstration purposes.
3. **`EXPOSE 22` & `CMD ["/usr/sbin/sshd", "-D"]`**  
   - Opens port 22 and runs the SSH daemon in the foreground (`-D`), preventing the container from immediately stopping.

---

### Module 3: `docker-compose.yml` (Lab Orchestration & Networking)

Docker Compose defines and connects all containers in a single configuration file.

```yaml
services:
  ansible-control:
    build:
      context: .
      dockerfile: Dockerfile.ansible
    container_name: ansible_control_container
    volumes:
      - ./playbooks:/ansible/playbooks
      - ./inventory:/ansible/inventory
    networks:
      - ansible_network

  client1:
    build:
      context: .
      dockerfile: Dockerfile.client
    container_name: client1_container
    networks:
      - ansible_network

  client2:
    build:
      context: .
      dockerfile: Dockerfile.client
    container_name: client2_container
    networks:
      - ansible_network

networks:
  ansible_network:
    driver: bridge
```

#### Key Concepts Explained:

1. **Volume Mounts (`volumes`)**  
   - `./playbooks:/ansible/playbooks` maps your host machine's `./playbooks` directory to `/ansible/playbooks` inside the container. Any edits made on your host machine are instantly available inside the container without rebuilding the image.
2. **Bridge Network & DNS Resolution (`ansible_network`)**  
   - Custom Docker bridge networks automatically provide DNS resolution using service names (`client1`, `client2`). The control node can ping `client1` directly by hostname.

---

### Module 4: `playbooks/inventory.ini` (Ansible Inventory & Connection Variables)

The inventory file tells Ansible which target hosts to manage and how to connect to them.

```ini
[clients]
client1 ansible_host=client1
client2 ansible_host=client2

[all:vars]
ansible_user=root
ansible_password=password
ansible_connection=ssh
# Disable host key checking so Ansible doesn't prompt you to accept SSH key on first connection
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

#### Key Concepts Explained:

1. **Host Groups (`[clients]`)**  
   - Groups target hosts under a single name. You can target all hosts in this group in playbooks or CLI commands (`ansible clients ...`).
2. **Host Definitions (`ansible_host=...`)**  
   - Maps Ansible host alias (`client1`) to the network hostname resolved by Docker (`client1`).
3. **Ansible Connection Variables (`[all:vars]`)**  
   - **`ansible_user` / `ansible_password`**: Authentication credentials.
   - **`ansible_connection=ssh`**: Directs Ansible to use standard SSH.
   - **`ansible_ssh_common_args`**: `-o StrictHostKeyChecking=no` disables SSH host key prompt verification, essential for ephemeral lab environments where container SSH keys change on every rebuild.

---

### Module 5: `playbooks/setup.yml` (Ansible Playbook Automation)

A playbook is a YAML file containing a list of tasks that enforce a desired state on target nodes.

```yaml
---
- name: Configure Client Servers
  hosts: clients
  become: yes # Run as root

  tasks:
    - name: Ensure Nginx is installed
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Ensure python3-pip is installed
      apt:
        name: python3-pip
        state: present
```

#### Key Concepts Explained:

1. **Play Structure (`hosts: clients`, `become: yes`)**  
   - `hosts: clients` targets all hosts defined in the `[clients]` inventory group.
   - `become: yes` enables privilege escalation (sudo/root execution).
2. **Declarative Tasks & Idempotency**  
   - **`apt` module**: Manages Debian/Ubuntu packages.
   - **`state: present`**: Idempotent configuration—Ansible checks if Nginx/PIP are already installed. If installed, Ansible skips installation without making unnecessary changes.
   - **`update_cache: yes`**: Equivalent to `apt-get update` before installing.

---

## 🛠️ Hands-On Exercises to Try

Once you have verified the lab, try expanding your Ansible skills:

1. **Add a Custom HTML File Task**  
   Modify `playbooks/setup.yml` using Ansible's `copy` or `template` module to deploy a custom `index.html` file to `/var/www/html/index.html` on `client1` and `client2`.
2. **Start the Nginx Service**  
   Add a `service` task to `playbooks/setup.yml` to ensure Nginx is running (`state: started`).
3. **Add a Third Client**  
   Add `client3` to `docker-compose.yml` and `inventory.ini`, then re-run `docker compose up -d` and test Ansible automation across 3 target nodes.
