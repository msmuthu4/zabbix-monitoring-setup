# Zabbix Monitoring Setup — Ubuntu vs RHEL-family

Zabbix server + frontend + agent install for infrastructure monitoring, shown on two OS families: Ubuntu (apt) and Rocky Linux (dnf), side by side.

## Architecture

- Single-node Zabbix stack: Zabbix server, MySQL/MariaDB backend, PHP frontend behind Apache, and the local Zabbix agent monitoring the server itself
- Zabbix server polls/receives data from agents on monitored hosts and stores it in MySQL/MariaDB
- Frontend (PHP, served by Apache) reads from the same database to render dashboards, triggers, and alerts
- Firewall rules permit TCP 10050 (agent) and 10051 (server) between monitored hosts and the Zabbix server, plus 80/443 to the frontend

## Prerequisites

- A host running Ubuntu 22.04+ or Rocky Linux 9+ (or another current RHEL-family distro — AlmaLinux 9, RHEL 9)
- Root or sudo access
- MySQL or MariaDB available locally or reachable over the network
- Ports 10050/10051/80 open between the Zabbix server and any hosts it will monitor

---

## Method 1: Zabbix 7.0 LTS on Ubuntu

> **Check the current release before you start.** This guide uses Zabbix **7.0 LTS** (7.0.27 as of this writing) — active support runs through mid-2027 and security support through mid-2029. The original source notes used Zabbix 6.0, which left active support in February 2025 and is now in security-fixes-only mode. Confirm the current recommended LTS at [zabbix.com/download](https://www.zabbix.com/download) and substitute it everywhere `<zabbix-version>` appears below.

### 1. Install MariaDB

```bash
apt update && apt upgrade -y
apt -y install software-properties-common curl ca-certificates

curl -LsS -O https://downloads.mariadb.com/MariaDB/mariadb_repo_setup
bash mariadb_repo_setup --mariadb-server-version=10.11
apt update
apt -y install mariadb-server mariadb-client
```

### 2. Create the Zabbix database

```bash
mysql -u root
```

```sql
CREATE DATABASE zabbix character set utf8mb4 collate utf8mb4_bin;
CREATE USER zabbix@localhost IDENTIFIED BY '<your-strong-password>';
GRANT ALL PRIVILEGES ON zabbix.* TO zabbix@localhost;
FLUSH PRIVILEGES;
QUIT;
```

> The original source's CentOS section had this same grant statement written with curly "smart" quotes (`identified by 'zabbix'​;` using ‘ ’ instead of straight `'`) — pasted as-is into a MySQL shell that throws a syntax error. Always use plain ASCII single quotes in SQL.

### 3. Install Zabbix

```bash
wget https://repo.zabbix.com/zabbix/<zabbix-version>/ubuntu/pool/main/z/zabbix-release/zabbix-release_<zabbix-version>-2+ubuntu24.04_all.deb
dpkg -i zabbix-release_<zabbix-version>-2+ubuntu24.04_all.deb
apt update

apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent2
```

> The original source installed the legacy `zabbix-agent` (C-based). Current Zabbix recommends **Agent 2** (`zabbix-agent2`), a Go-based rewrite with plugin support and lower overhead, as the default for new installs. The legacy agent still works and is still packaged, but Agent 2 is the modern choice.

### 4. Import the schema and configure the server

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p'<your-strong-password>' zabbix

nano /etc/zabbix/zabbix_server.conf
```

```ini
DBName=zabbix
DBUser=zabbix
DBPassword=<your-strong-password>
```

### 5. Configure the agent and Apache, then start everything

```bash
nano /etc/zabbix/zabbix_agent2.conf
```

```ini
Hostname=<your-hostname>
```

```bash
vim /etc/zabbix/apache.conf
# php_value date.timezone <Your/Timezone>

systemctl restart zabbix-server zabbix-agent2 apache2
systemctl enable zabbix-server zabbix-agent2 apache2

ufw allow proto tcp from any to any port 10050,10051
```

### 6. Access the web UI

```
http://<zabbix-server-ip>/zabbix/
```

---

## Method 2: Zabbix 7.0 LTS on Rocky Linux 9

> **The original source used CentOS 7 with Zabbix 5.0.** CentOS Linux 7 reached full end of life on June 30, 2024 (no security updates of any kind since), and Zabbix 5.0 reached full end of life in May 2025. Both are unsafe to deploy today. This method uses Rocky Linux 9 (a drop-in CentOS replacement) and current Zabbix 7.0 LTS instead — substitute AlmaLinux 9 or RHEL 9 if you prefer.

### 1. Base setup

```bash
dnf install -y bind-utils cloud-utils-growpart open-vm-tools qemu-guest-agent \
  nano wget git net-tools htop iotop iftop

systemctl stop firewalld
systemctl disable firewalld

setenforce 0
sed -i 's/^SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config
```

> Disabling the firewall and SELinux (carried over from the original source) is a lab/test shortcut. For anything beyond a personal lab, leave both enabled and instead open only the specific ports Zabbix needs (`firewall-cmd --add-service=zabbix-server`, etc.) and apply the `zabbix-selinux-policy` package instead of disabling SELinux outright.

### 2. Install Zabbix, the agent, and MariaDB

```bash
rpm -Uvh https://repo.zabbix.com/zabbix/<zabbix-version>/rocky/9/x86_64/zabbix-release-<zabbix-version>-1.el9.noarch.rpm
dnf clean all

dnf install -y zabbix-server-mysql zabbix-web-mysql zabbix-apache-conf \
  zabbix-sql-scripts zabbix-selinux-policy zabbix-agent2 mariadb-server

systemctl enable --now mariadb
```

> The original CentOS 7 source relied on Software Collections (`centos-release-scl`, `rh-php72-php-fpm`) to get a current-enough PHP version, because CentOS 7's native PHP was too old for Zabbix's frontend. Rocky Linux 9 ships PHP 8.x natively, so the Zabbix frontend package pulls in everything it needs directly — no SCL layer required. This also means the source's `php-fpm` config path (`/etc/opt/rh/rh-php72/php-fpm.d/zabbix.conf`) doesn't apply; use `/etc/php-fpm.d/zabbix.conf` instead.

### 3. Create the Zabbix database

```bash
mysql_secure_installation
mysql -uroot -p
```

```sql
CREATE DATABASE zabbix character set utf8mb4 collate utf8mb4_bin;
CREATE USER zabbix@localhost IDENTIFIED BY '<your-strong-password>';
GRANT ALL PRIVILEGES ON zabbix.* TO zabbix@localhost;
FLUSH PRIVILEGES;
QUIT;
```

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p'<your-strong-password>' zabbix
```

### 4. Configure the server, frontend, and agent

```bash
nano /etc/zabbix/zabbix_server.conf
```

```ini
DBPassword=<your-strong-password>
```

```bash
nano /etc/php-fpm.d/zabbix.conf
# php_value[date.timezone] = <Your/Timezone>   ## uncomment and set
```

### 5. Start and enable everything

```bash
systemctl restart zabbix-server zabbix-agent2 httpd php-fpm
systemctl enable zabbix-server zabbix-agent2 httpd php-fpm
```

### 6. Access the web UI

```
http://<zabbix-server-ip>/zabbix/
```

## Lessons Learned

- Zabbix 5.0 reached full end of life (no security fixes at all) in May 2025, and Zabbix 6.0 left active support in February 2025 — check [zabbix.com/life_cycle_and_release_policy](https://www.zabbix.com/life_cycle_and_release_policy) before standardizing on a version, and prefer the current LTS for anything long-lived.
- CentOS Linux 7 reached full end of life on June 30, 2024. Any guide still targeting it (including the source notes this repo was built from) needs a distro swap, not just a Zabbix version bump — Rocky Linux, AlmaLinux, or RHEL are the direct successors.
- Curly/smart quotes copied from a document into a SQL shell will fail silently or throw a syntax error — always retype quotes as plain ASCII when moving commands from a doc/spreadsheet into a terminal.
- Zabbix Agent 2 (Go-based) is the modern default for new installs — better plugin support, lower resource use — though the legacy C agent (`zabbix-agent`) is still maintained for compatibility.
- The CentOS 7-era reliance on Software Collections (`rh-php72`, etc.) for a modern PHP version disappears entirely once you're on a current RHEL-family release, since the OS now ships a current PHP natively — one less moving part to maintain.
- Disabling the firewall and SELinux is fine for a disposable lab VM; for anything else, open the specific Zabbix ports and use the `zabbix-selinux-policy` package instead.

## Security Note

This guide uses placeholders (`<your-strong-password>`, `<zabbix-server-ip>`, `<your-hostname>`, etc.) in place of real credentials and IPs — the original source notes had a hardcoded shared password (`stackmax`) reused across the database user and several other services, plus real-looking lab IP addresses. Generate a unique, strong password for the Zabbix database user, never commit `zabbix_server.conf` or database credentials to a public repository, and restrict the Zabbix frontend to trusted networks or put it behind a VPN/reverse proxy with TLS.
