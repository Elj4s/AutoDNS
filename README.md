# AutoDNS

**Automated, idempotent deployment of a Pi-hole DNS ad-blocking server with a UFW firewall using Ansible.**  

[screen capture here]

* **Authors:** Arttu Pellosniemi & Anssi Seppälä
* **License:** GNU General Public License v3.0 

---

## Prerequisites

This setup has so far only been tested on Debian 13. Compatibility with other Linux distributions has not been verified.

* **Control machine:** Linux machine with `ansible` and `git` installed 
* **Target machine:** Linux host with `sudo` privileges
* **Remote deployment:** SSH access configured from the control machine to the target machine's IP address 

## Quick start guide

Deploy AutoDNS to a target host (local machine or remote server over SSH):

```bash
# 1. Clone the repository
git clone https://github.com/Elj4s/AutoDNS.git
cd AutoDNS

# 2. Install required Ansible collections
ansible-galaxy collection install -r requirements.yml

# 3. Create your environment configuration from the example template
cp group_vars/all.yml.example group_vars/all.yml

# 4. Review and edit group_vars/all.yml and hosts.ini (see "Configuration" below)
nano group_vars/all.yml
nano hosts.ini

# 5. Run the playbook
ansible-playbook -i hosts.ini site.yml --ask-become-pass
```

---

## Project architecture

AutoDNS follows an Infrastructure-as-Code approach with a single source of truth (`group_vars/all.yml`) and modular roles:

```
.
├── ansible.cfg                 # Project-specific Ansible configuration
├── hosts.ini                   # Target inventory 
├── site.yml                    # Main playbook for all roles
├── requirements.yml           # Ansible collection dependencies
├── LICENSE                     # License file
├── README.md                   # Project documentation
├── group_vars/
│   ├── all.yml.example         # Template for shared autodns_* variables
│   └── all.yml                 # Active configuration 
└── roles/
    ├── common/                 # Base system packages and prerequisites
    │   └── tasks/main.yml
    ├── firewall/               # UFW firewall rules and SSH protection
    │   └── tasks/main.yml
    ├── pihole/                 # Pi-hole installation, defaults, and templates
    │   ├── defaults/main.yml
    │   ├── handlers/main.yml
    │   ├── tasks/main.yml
    │   └── templates/setupVars.conf.j2
    └── adlists/                # Automated Pi-hole DNS blocklist management
        ├── defaults/main.yml
        └── tasks/main.yml
```

---

## Configuration

1. **Inventory (`hosts.ini`):**
   Specify your target machine in `hosts.ini`. For example:

   ```ini
   [pihole]
   192.168.1.50 ansible_user=debian
   ```
   *(For local-only testing on the control machine itself, `localhost ansible_connection=local` can be used.)*

2. **Global Variables (`group_vars/all.yml`):** Copy `group_vars/all.yml.example` to `group_vars/all.yml` and adjust the `autodns_*` variables for your network (such as trusted networks, DNS/web ports, and SSH settings).

3. **Pi-hole Web Interface Password (`group_vars/all.yml`):**

   Before running the playbook, replace the `CHANGE_ME` placeholder
   in `pihole_web_password` with your own secure password.

   This password is used for the Pi-hole web interface and API authentication.

> [!IMPORTANT]
> **For remote SSH deployments:** Ensure `autodns_ssh_enabled: true` and `autodns_ssh_port` matches your SSH port (default `22`) before running the playbook so that UFW won't block your SSH session when the firewall is enabled.

---

## Verification

After `ansible-playbook` completes successfully, verify that everything is in order:

1. **Firewall rules (on target host):**
   ```bash
   sudo ufw status verbose
   ```
   Confirm that ports are allowed or blocked as configured.

2. **DNS ad-blocking (from control or target):**
   ```bash
   # Blocked domain (should return 0.0.0.0)
   dig @<target-ip> doubleclick.net

   # Regular domain (should resolve normally)
   dig @<target-ip> wikipedia.org
   ```

3. **Pi-hole Admin Interface:**
   Open `https://<target-ip>/admin` in a browser to inspect live logs and blocking statistics.

## Project Demo Video

[link here]

