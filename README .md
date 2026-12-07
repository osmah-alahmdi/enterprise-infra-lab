# Enterprise IT Infrastructure Lab

> A fully virtualized small-enterprise network: MikroTik routing, Active Directory (Samba), DNS filtering, file sharing, SIEM, monitoring, and AI-assisted alert triage delivered to Telegram.

![Proxmox](https://img.shields.io/badge/Proxmox-VE%209-E57000?logo=proxmox&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik-CHR%207.20-293239?logo=mikrotik&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![Samba](https://img.shields.io/badge/Samba-AD%20DC-1E6EB5)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![AdGuard Home](https://img.shields.io/badge/AdGuard-Home-68BC71?logo=adguard&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-4.14.3-3595F9?logo=wazuh&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-7.0%20LTS-D40000?logo=zabbix&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-automation-EA4B71?logo=n8n&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local%20AI-000000?logo=ollama&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## Table of Contents

1. [About](#about)
2. [Features](#features)
3. [Technologies](#technologies)
4. [Network Design](#network-design)
5. [Installation](#installation)
6. [Usage Examples](#usage-examples)
7. [Test Results](#test-results)
8. [Screenshots](#screenshots)
9. [Repository Structure](#repository-structure)
10. [Known Limitations and Security Notes](#known-limitations-and-security-notes)
11. [Roadmap](#roadmap)
12. [Contributing](#contributing)
13. [License](#license)
14. [Contact](#contact)

---

## About

This project builds a small-company IT environment entirely on virtual machines (VMware Workstation and Proxmox VE) and documents every step. It covers the pieces a small organization typically needs: a router, a Windows domain, shared storage, DNS-level ad and malware blocking, centralized security monitoring, infrastructure monitoring, and automated alerting.

**The problem it addresses:** setting up and connecting these services is usually learned in isolation. This lab shows how they fit together in one network, including the real errors hit along the way (DNS conflicts on port 53, blocked package repositories, slow downloads) and how they were fixed.

> **Disclaimer:** This is a learning/lab project. Several settings (relaxed password policy, HTTP-only services, open test shares) are intentionally lab-grade. See [Known Limitations and Security Notes](#known-limitations-and-security-notes) before reusing anything in production.

---

## Features

**Networking (MikroTik CHR)**
- WAN port bridged to the physical network (DHCP client) and LAN port on VMware `VMnet8`.
- DHCP server for `10.0.0.0/24` handing out `10.0.0.30 – 10.0.0.254`, keeping the lower range for static server addresses.
- Source NAT for internet access and a firewall rule allowing SNMP (UDP 161) for monitoring.
- Network bonding (`balance-rr`) between the router and Proxmox for higher transfer speed.

**Virtualization (Proxmox VE)**
- Ubuntu Server VMs created from ISO.
- Free (no-subscription) repositories instead of enterprise ones.
- ZFS RAID 10 pool built from four virtual disks.
- VM backups (snapshot mode, ZSTD compression), a scheduled backup job, and VM migration by copying backup files between Proxmox hosts.

**Identity (Samba Active Directory)**
- Domain controller for `PROJECTE.COM` with internal DNS and Kerberos.
- Windows 10 Pro client joined to the domain; administration from Windows with RSAT and an MMC console (AD Users and Computers, DNS, Group Policy Management).
- Three departments (HR, Accounting, Management), each with its own security group and users.
- Group Policy Object that applies one wallpaper to every domain user, loaded from a network share.

**File server (Samba member server)**
- Joins the domain (`security = ADS`, winbind, RID-based ID mapping).
- One share with a folder per department; POSIX ACLs give the management group full access to all folders while other groups stay limited to their own.

**DNS filtering (AdGuard Home in Docker)**
- Persistent configuration and data volumes, auto-restart policy.
- Encrypted upstream resolvers (DoH: Quad9, Cloudflare, Google) plus plain upstreams, queried in parallel.
- Blocklists for ads, trackers, phishing and malware (HaGeZi, OISD, URLHaus, Phishing Army, and others).
- Router and domain DNS configured to forward to it.

**Security monitoring (Wazuh)**
- Wazuh 4.14.3 server deployed from the official OVA.
- Agents on Linux and Windows hosts.
- SSH brute-force detection verified with a Kali Linux attacker (Hydra) inside the lab.

**Infrastructure monitoring (Zabbix)**
- Zabbix 7.0 LTS in Docker; Zabbix Agent 2 on Proxmox and Docker hosts; MikroTik monitored over SNMP.
- Dashboards for host health and disk warnings.

**Automation and local AI (n8n + Ollama + Telegram)**
- Wazuh alerts are forwarded to an n8n webhook by a custom integration script.
- n8n filters alerts by severity, summarizes them with a locally hosted LLM (Ollama), and sends the summary to a Telegram bot.

---

## Technologies

| Area | Technology |
|---|---|
| Hypervisors | VMware Workstation, Proxmox VE 9 |
| Router | MikroTik RouterOS CHR 7.20 (Winbox) |
| Server OS | Ubuntu Server 24.04 LTS, Amazon Linux 2023 (Wazuh OVA) |
| Directory / file services | Samba (AD DC and member server), Kerberos, winbind |
| Clients | Windows 10 Pro (domain client), Windows 11 (admin workstation with RSAT) |
| DNS filtering | AdGuard Home (Docker) |
| SIEM | Wazuh 4.14.3 |
| Monitoring | Zabbix 7.0 LTS (Docker), Zabbix Agent 2, SNMP v2c |
| Automation | n8n (Docker), Python 3 |
| Local AI | Ollama with `qwen2.5vl:3b` (CPU-only) |
| Notifications | Telegram Bot API |
| Attack simulation | Kali Linux, Hydra |

---

## Network Design

IP addresses below come from the lab notes; adjust them to your environment.

| Host | Role | Address |
|---|---|---|
| MikroTik CHR | Router, DHCP, NAT, SNMP | `10.0.0.1` |
| `pro-ad` | Samba AD DC, domain DNS | `10.0.0.5` |
| `pro-fs` | Samba file server | `10.0.0.6` |
| AdGuard Home | DNS filtering | `10.0.0.7` |
| Proxmox VE | Hypervisor | `10.0.0.10` |
| Zabbix | Monitoring | `10.0.0.13` |
| Wazuh | SIEM | `10.0.0.14` |
| n8n | Automation | `10.0.0.21:5678` |
| Ollama | Local LLM API | `10.0.0.22:11434` |

```mermaid
flowchart LR
    NET((Internet)) --- R["MikroTik CHR<br/>10.0.0.1"]
    R --- AD["Samba AD DC<br/>pro-ad 10.0.0.5"]
    R --- FS["File server<br/>pro-fs 10.0.0.6"]
    R --- DNS["AdGuard Home<br/>10.0.0.7"]
    R --- PVE["Proxmox VE<br/>10.0.0.10"]
    R --- ZBX["Zabbix<br/>10.0.0.13"]
    R --- WZ["Wazuh<br/>10.0.0.14"]
    R --- N8N["n8n<br/>10.0.0.21"]
    R --- OLL["Ollama<br/>10.0.0.22"]
    R --- WIN["Windows clients"]
```

**Alert pipeline**

```mermaid
flowchart LR
    A["Agents<br/>(Linux / Windows)"] --> M["Wazuh manager"]
    M -->|custom-n8n integration| W["n8n webhook"]
    W --> F{"rule.level > 7?"}
    F -->|yes| S["Summarization chain<br/>Ollama qwen2.5vl:3b"]
    F -->|no| X["Dropped"]
    S --> T["Telegram bot"]
```

**DNS flow:** clients receive DNS from the router/domain → domain DNS (`10.0.0.5`) resolves internal names and AdGuard (`10.0.0.7`) filters external lookups → encrypted upstream resolvers.

---

## Installation

Recommended order. Every command assumes Ubuntu Server 24.04 unless stated otherwise. Replace `<...>` placeholders.

### 0. Host requirements
- VMware Workstation with hardware virtualization enabled (required to run VMs inside the Proxmox VM).
- For the Proxmox VM: minimum 8 GB RAM, 4 CPU cores, 40 GB disk (plus extra disks for ZFS).
- A stable internet connection: several steps pull large images and packages.

### 1. MikroTik router
1. Download the CHR image from the official MikroTik site and import it into VMware.
2. Adapter 1: **Bridged** (WAN). Adapter 2: **Custom → VMnet8** (LAN, with VMware's DHCP disabled for that network).
3. Connect with Winbox. Check that the DHCP client on the WAN port obtained an address.
4. Rename ports to `IN-ether1` / `OUT-ether2`, assign `10.0.0.1/24` to the LAN port.
5. Add a source NAT rule for internet access.
6. Set up the DHCP server (pool `10.0.0.30-10.0.0.254`, gateway `10.0.0.1`).
7. Allow UDP 161 on the firewall input chain (for Zabbix SNMP).

### 2. Proxmox VE
1. Create a VM with the virtualization engine option enabled, then install Proxmox from ISO. Use a static IP.
2. Switch to free repositories:
   ```bash
   rm /etc/apt/sources.list.d/pve-enterprise.sources
   cat > /etc/apt/sources.list.d/pve-no-subscription.sources <<'EOF'
   Types: deb
   URIs: http://download.proxmox.com/debian/pve
   Suites: trixie
   Components: pve-no-subscription
   Architectures: amd64
   Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
   EOF
   apt update && apt dist-upgrade
   ```
   If `apt update` still fails on the Ceph enterprise repository, comment out every line in `/etc/apt/sources.list.d/ceph.sources`.
3. Upload the Ubuntu Server ISO (local storage → ISO Images) and create VMs.
4. Create the ZFS pool: *Node → Disks → ZFS → Create: ZFS*, RAID level `RAID10`, four disks.
5. Backups: *VM → Backup → Backup now*, or *Datacenter → Backup* for a scheduled job. To move a VM to another Proxmox host, copy the backup file into `/var/lib/vz/dump` on the target (for example with WinSCP) and restore it.

### 3. Samba Active Directory domain controller (`pro-ad`)
```bash
sudo apt update
sudo apt install -y samba winbind krb5-config smbclient dnsutils net-tools
# Kerberos realm prompt: enter the domain in UPPERCASE, e.g. PROJECTE.COM

sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.original
sudo samba-tool domain provision --use-rfc2307 --interactive
#   Realm: PROJECTE.COM   Domain: PROJECTE   DNS backend: SAMBA_INTERNAL
#   DNS forwarder: your router or a public DNS   Administrator password: <choose>

sudo cp /var/lib/samba/private/krb5.conf /etc/
```
Point the server at itself for DNS in `/etc/resolv.conf`:
```
nameserver 10.0.0.5
search projecte.com
```
Disable the services that are not needed or that conflict with Samba's built-in DNS (port 53), then enable the AD DC service:
```bash
sudo systemctl disable --now smbd nmbd winbind systemd-resolved.service
sudo systemctl unmask samba-ad-dc.service
sudo systemctl enable samba-ad-dc.service
sudo systemctl start samba-ad-dc.service
sudo netstat -antp | egrep 'smbd|samba'     # verify listening ports
```

**Users and groups (example for one department)**
```bash
samba-tool group add hr
samba-tool user add hr-manager '<password>'
samba-tool group addmembers hr hr-manager,hr-specialist,hr-recruitment
```
Repeat for Accounting (`acc`) and Management (`mang`).

**Windows client:** set the preferred DNS to `10.0.0.5`, check `ping projecte.com`, then join the domain (*System Properties → Change → Domain*). Windows must be a **Pro** edition. Sign in as `PROJECTE\<user>`.

**Administration tools:** install *Remote Server Administration Tools* on a domain-joined Windows machine, run `mmc`, and add the snap-ins *Active Directory Users and Computers*, *DNS* and *Group Policy Management*.

**Group Policy example (domain-wide wallpaper):** Group Policy Management → *Create a GPO in this domain and link it here* → *User Configuration → Administrative Templates → Desktop → Desktop → Desktop Wallpaper* → Enabled, with the UNC path of an image on the file share.

### 4. File server (`pro-fs`)
```bash
sudo apt update && sudo apt install -y samba krb5-config winbind smbclient libnss-winbind acl
sudo systemctl stop smbd nmbd winbind
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.bak
```
`/etc/resolv.conf` → `nameserver 10.0.0.5` and `search projecte.com`. `/etc/hosts` → map the server's hostname and domain name. Then create `/etc/samba/smb.conf`:

```ini
[global]
   workgroup = PROJECTE
   security = ADS
   realm = PROJECTE.COM

   idmap config * : backend = tdb
   idmap config * : range = 3000-7999

   idmap config PROJECTE : backend = rid
   idmap config PROJECTE : range = 10000-999999

   winbind enum users = yes
   winbind enum groups = yes
   winbind use default domain = yes
   winbind refresh tickets = yes

   vfs objects = acl_xattr
   map acl inherit = yes
   store dos attributes = yes

[file_share]
   path = /srv/samba/file_share
   read only = no
   writable = yes
   guest ok = no
   create mask = 0775
   directory mask = 0775
```
```bash
sudo testparm                                  # validate the file
sudo net ads join -U Administrator             # join the domain
sudo systemctl restart smbd nmbd winbind
sudo systemctl enable smbd nmbd winbind

sudo mkdir -p /srv/samba/file_share/{hr,accounting,manager}
sudo chown Administrator:Administrator /srv/samba/file_share
sudo chown Administrator:hr  /srv/samba/file_share/hr
sudo chown Administrator:acc /srv/samba/file_share/accounting
sudo chown Administrator:mang /srv/samba/file_share/manager
sudo chmod 770 /srv/samba/file_share/{hr,accounting,manager}

# Management group gets full access everywhere (-d = default for new files)
sudo setfacl -R -m   g:mang:rwx /srv/samba/file_share
sudo setfacl -R -d -m g:mang:rwx /srv/samba/file_share
```
From Windows, open `\\pro-fs\file_share` (or `\\<server-ip>\file_share`) and sign in with a domain account.

### 5. AdGuard Home
```bash
sudo apt update && sudo apt install -y docker.io
mkdir -p ~/adguard/work ~/adguard/conf

# Only if port 53 is already taken by Ubuntu's stub resolver:
sudo systemctl stop systemd-resolved && sudo systemctl disable systemd-resolved

sudo docker run --name adguardhome \
  --restart unless-stopped \
  -v ~/adguard/work:/opt/adguardhome/work \
  -v ~/adguard/conf:/opt/adguardhome/conf \
  -p 53:53/tcp -p 53:53/udp \
  -p 67:67/udp -p 68:68/udp \
  -p 80:80/tcp -p 443:443/tcp -p 443:443/udp -p 3000:3000/tcp \
  -d adguard/adguardhome
```
Open `http://<server-ip>:3000`, complete the wizard and create an admin account. Then:
- **Settings → DNS settings → Upstream servers:** `https://dns10.quad9.net/dns-query`, `https://dns.cloudflare.com/dns-query`, `https://dns.google/dns-query`, `1.1.1.1`, `8.8.8.8`; mode **Parallel requests**.
- **Filters → DNS blocklists:** add HaGeZi Ultimate/Pro, OISD Big, URLHaus malicious URLs, Phishing URL Blocklist, Phishing Army, The Big List of Hacked Malware Web Sites, uBlock Badware risks, AdGuard DNS Popup Hosts, Dandelion Sprout's Anti Push Notifications, and the AdGuard Arabic filter. Use *Check for updates* afterwards.
- On the router (**IP → DNS**) add `10.0.0.7` as a DNS server, and point client DNS to it.

*Troubleshooting:* if `docker pull` fails with `i/o timeout` on `registry-1.docker.io`, add `nameserver 8.8.8.8` and `nameserver 8.8.4.4` above the existing line in `/etc/resolv.conf` and retry. If `docker run` complains the name is in use, run `sudo docker rm -f adguardhome` and start again.

### 6. Zabbix
1. Install Docker from the official Docker repository.
2. Create a `zabbix-server` folder and a `docker-compose.yml` using the official Zabbix Docker Compose definition (Zabbix 7.0 Alpine images, MariaDB, Nginx web frontend on port 8080).
3. `sudo docker compose up -d`, then open `http://<zabbix-ip>:8080`. Sign in with the default admin account and **change its password immediately**.
4. On each monitored Linux host, add the Zabbix repository and install the agent:
   ```bash
   sudo apt install -y zabbix-agent2
   sudo nano /etc/zabbix/zabbix_agent2.conf
   ```
   ```
   Server=<zabbix-ip>
   ServerActive=<zabbix-ip>
   Hostname=<name-used-in-zabbix>
   ```
   ```bash
   sudo systemctl restart zabbix-agent2 && sudo systemctl enable zabbix-agent2
   ```
5. In Zabbix add the host with templates *Linux by Zabbix agent* (and *Docker by Zabbix agent 2* for Docker hosts). For Docker hosts also run `sudo usermod -aG docker zabbix` and restart the agent.
6. **MikroTik over SNMP:** on the router enable SNMP (*IP → SNMP*), create a community, then add a host in Zabbix with an SNMP interface (v2) and the *MikroTik by SNMP* template.

### 7. Wazuh
1. Download the Wazuh 4.14.3 OVA from the official documentation and import it into VMware (defaults: 8 GB RAM, 4 CPUs, 50 GB disk). The Docker deployment was tried first but failed on a slow connection, so the OVA was used.
2. Log in to the console with the default OVA credentials shown on screen, set a static IP, and change the default passwords (console and dashboard).
3. Deploy an agent: in the dashboard use **Deploy new agent**, choose the OS, enter the manager IP and an agent name, and run the generated commands on the endpoint. For Debian/Ubuntu endpoints the steps are: install `gnupg` and `apt-transport-https`, import the Wazuh GPG key, add the repository, then install the package with `WAZUH_MANAGER` and `WAZUH_AGENT_NAME` set.
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now wazuh-agent
   ```
4. *Note:* the OVA is Amazon Linux 2023. Network settings are in `/etc/systemd/network/` and `/etc/sysconfig/network-scripts/`.

### 8. Ollama (local AI)
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen2.5vl:3b
```
The installer reports CPU-only mode when no GPU is available (VMware does not pass a GPU through), so a small model was chosen. For n8n on another host to reach the API, Ollama must listen on the LAN interface (for example `OLLAMA_HOST=0.0.0.0:11434` in a systemd override). Restrict access with a firewall.

### 9. n8n
```bash
mkdir n8n_server && cd n8n_server
mkdir n8n-data
sudo chown -R 1000:1000 n8n-data
sudo chmod -R 755 n8n-data
sudo usermod -aG docker $USER
```
`.env` (copy from `.env.example` and set your own values; never commit the real file):
```env
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=change_me
N8N_HOST=<server-ip>
N8N_PORT=5678
N8N_PROTOCOL=http
N8N_SECURE_COOKIE=false
NODE_ENV=production
GENERIC_TIMEZONE=Asia/Aden
TZ=Asia/Aden
N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true
N8N_RUNNERS_ENABLED=true
```
`docker-compose.yml`:
```yaml
services:
  n8n:
    image: n8nio/n8n
    restart: always
    container_name: n8n-server
    ports:
      - "5678:5678"
    dns:
      - 8.8.8.8
      - 1.1.1.1
    env_file:
      - .env
    volumes:
      - ./n8n-data:/home/node/.n8n
```
```bash
docker compose up -d
```
Open `http://<server-ip>:5678` and create the owner account (recent n8n versions use this account, so the `N8N_BASIC_AUTH_*` variables may have no effect).

### 10. Connect Wazuh → n8n → Telegram

**Telegram:** create a bot with `@BotFather` (`/newbot`) and keep the token private. Get your chat ID from `@userinfobot`.

**n8n workflow:**
1. **Webhook** node, method `POST`.
2. **If** node: `{{ $json.body.rule.level }}` *is greater than* `7`.
3. **Summarization Chain** node with an **Ollama Chat Model** (base URL `http://<ollama-ip>:11434`, model `qwen2.5vl:3b`). Summarization method *Stuff*; prompt along the lines of: *"Analyze the following security alert like a SOC analyst … `{{ $('Webhook').item.json.body.full_log }}` … Provide a concise English summary."*
4. **Telegram → Send a text message**: credential = bot token, chat ID = yours, text = `{{ $json.output.text }}`.
5. **Publish** the workflow and use the **Production URL** of the webhook (the test URL only works while the editor is listening).

**Wazuh integration** (on the Wazuh manager), add before `</ossec_config>` in `/var/ossec/etc/ossec.conf`:
```xml
<integration>
  <name>custom-n8n</name>
  <hook_url>http://<n8n-ip>:5678/webhook/<webhook-id></hook_url>
  <alert_format>json</alert_format>
</integration>
```
Create `/var/ossec/integrations/custom-n8n` (the file name must match `<name>`; the script needs the `requests` Python package):
```python
#!/usr/bin/env python3
import sys
import json
import requests

alert_file = sys.argv[1]   # alert JSON file passed by Wazuh
hook_url = sys.argv[3]     # hook_url from ossec.conf

with open(alert_file, "r") as f:
    alert_json = json.load(f)

requests.post(hook_url, json=alert_json)
```
```bash
sudo chmod 750 /var/ossec/integrations/custom-n8n
sudo chown root:wazuh /var/ossec/integrations/custom-n8n
sudo systemctl restart wazuh-manager
```

---

## Usage Examples

**Verify the domain and DNS from a Windows client**
```cmd
ping projecte.com
```

**Verify AdGuard is filtering:** set a client's DNS to the AdGuard address and open `adblock-tester.com`, then check the AdGuard dashboard for blocked queries.

**Simulate an SSH brute-force attack** (only against your own lab machines):
```bash
nano pass.txt                        # a short test list; one valid password at the end
hydra -l <user> -P pass.txt ssh://<target-ip> -t 4 -V
```
Open the Wazuh dashboard → *Threat Hunting / Events*, filter by `rule.level` 7–14 and look for *"Multiple authentication failures followed by a success"* (MITRE technique: Brute Force). The same alert arrives in Telegram as a short AI-written summary.

**Check the file-share permissions:** sign in as a user from each department and confirm that each user only sees their own department folder, while the management user can open all of them.

---

## Test Results

| Test | Result |
|---|---|
| Domain join of Windows 10 Pro client | Successful; domain login works |
| File share per department | Department groups restricted to their own folder; management group has full access |
| AdGuard dashboard after switching a client to it | 31 of 79 DNS queries blocked (39.24%) in the first test |
| adblock-tester.com score | **78 / 100** with AdGuard DNS vs **51 / 100** with public DNS |
| Wazuh brute-force simulation | Level-12 alert generated (multiple failures followed by a success) |
| n8n → Ollama → Telegram | Alert summaries delivered to Telegram |

---

## Screenshots

Place images in `docs/images/` using these names.

| | |
|---|---|
| ![Network topology diagram](docs/images/topology.png) | ![AdGuard Home dashboard](docs/images/adguard-dashboard.png) |
| ![Active Directory Users and Computers](docs/images/ad-users-groups.png) | ![Group Policy wallpaper setting](docs/images/gpo-wallpaper.png) |
| ![Wazuh brute-force alert](docs/images/wazuh-bruteforce-alert.png) | ![Zabbix Proxmox dashboard](docs/images/zabbix-proxmox-dashboard.png) |
| ![n8n workflow](docs/images/n8n-workflow.png) | ![Telegram alert summary](docs/images/telegram-alert.png) |

> Blur or crop IP addresses, tokens, secrets and passwords in screenshots before publishing.

---

## Repository Structure

```
.
├── README.md                  # full setup guide for every component
├── LICENSE
├── .gitignore
└── docs/
    └── images/                # screenshots used in this README
```

All installation steps and configuration examples are inside this README.

---

## Known Limitations and Security Notes

This is a lab. Please do not copy these choices into production:

- **Relaxed AD password policy:** complexity, minimum length and history were disabled to create test users quickly. Use a strong policy in real deployments.
- **Plain HTTP** is used for n8n, Zabbix, AdGuard and the Wazuh integration hook. Put a TLS reverse proxy in front for real use.
- **Test share permissions** were opened widely during testing (`chmod 2777` on a test folder). Use the department ACL setup shown above instead.
- **Docker socket:** the notes granted the Zabbix user access to Docker. Adding the user to the `docker` group is enough; avoid `chmod 666 /var/run/docker.sock`.
- **Default credentials** (Zabbix, Wazuh OVA, Proxmox, test accounts) must be changed immediately.
- **Virtual hardware limits:** SMART disk monitoring and IOMMU/PCI passthrough do not work on virtual disks and GPUs, so Ollama runs on CPU only.
- **Proxmox API-token template in Zabbix** did not work in this nested VMware setup; the agent-based template was used instead.
- **Backup storage:** a scheduled backup job is documented, but no external backup target (such as NFS) was configured in the lab.
- Attack simulations (Hydra) must only be run against systems you own.

---

## Roadmap

Ideas for future improvements (not implemented yet):

- [ ] TLS reverse proxy for the web interfaces
- [ ] Stronger AD password policy and a second domain controller
- [ ] External backup target (NFS or Proxmox Backup Server)
- [ ] Pin container image versions instead of `latest`
- [ ] Infrastructure-as-code (Ansible) for repeatable builds
- [ ] Run Ollama on hardware with a GPU for faster summaries
- [ ] Add more Wazuh rules and map more alert types to n8n workflows
- [ ] Proxmox host monitoring on physical hardware (SMART, IOMMU)

---

## Contributing

Contributions, corrections and suggestions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-improvement`.
3. Commit with a clear message: `git commit -m "Describe the change"`.
4. Push and open a Pull Request.

Please never include real passwords, tokens, or internal data in commits or issues.

---

## License

Released under the [MIT License](LICENSE).

---

## Contact

- **Author:** osama alahmdy
- **GitHub:** osmah-alahmdi
- **Email:** osamhalahmdy4@gmail.com
