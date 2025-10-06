# Configuration Reference

## Cowrie Configuration (`etc/cowrie.cfg`)

### Basic Honeypot Settings

```ini
[honeypot]
# Hostname displayed to attackers
hostname = raspberrypi

# SSH listening configuration
listen_endpoints = tcp:2222:interface=0.0.0.0
ssh_version_string = SSH-2.0-OpenSSH_7.4p1

# Maximum number of concurrent connections
max_concurrent_connections = 20

# Authentication settings
auth_class = UserDB
userdb_file = etc/userdb.txt

# Filesystem simulation
filesystem_file = share/cowrie/fs.pickle
contents_path = honeyfs

# Session timeout (seconds)
session_timeout = 3600

# Interactive shell settings
interactive_timeout = 180
```

### Telnet Configuration

```ini
[telnet]
# Enable Telnet honeypot
enabled = true
listen_endpoints = tcp:2323:interface=0.0.0.0

# Telnet specific settings
username_prompt_regex = .*ogin:\s*
password_prompt_regex = .*assword:\s*
```

### Logging Configuration

```ini
[output_jsonlog]
enabled = true
logfile = var/log/cowrie/cowrie.json

[output_textlog]
enabled = true
logfile = var/log/cowrie/cowrie.log

[output_mysql]
enabled = false
host = localhost
database = cowrie
username = cowrie
password = secret
port = 3306
```

### DShield Integration

```ini
[output_dshield]
enabled = true
userid = YOUR_DSHIELD_USER_ID
auth_key = YOUR_DSHIELD_AUTH_KEY
batch_size = 100
debug = false
```

## Firewall Configuration

### iptables Rules (`/etc/iptables/rules.v4`)

```bash
# Complete iptables configuration for honeypot security

*filter
:INPUT DROP [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]

# Allow loopback traffic
-A INPUT -i lo -j ACCEPT

# Allow established and related connections
-A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# SSH administration access (change port for security)
-A INPUT -p tcp --dport 22222 -m state --state NEW -j ACCEPT

# Allow ping for network diagnostics
-A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/second -j ACCEPT

# Rate limiting for honeypot connections
-A INPUT -p tcp --dport 22 -m recent --set --name SSH
-A INPUT -p tcp --dport 22 -m recent --update --seconds 60 --hitcount 10 --name SSH -j DROP
-A INPUT -p tcp --dport 23 -m recent --set --name TELNET
-A INPUT -p tcp --dport 23 -m recent --update --seconds 60 --hitcount 10 --name TELNET -j DROP

# Log all dropped packets
-A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables DROP: " --log-level 7

# Drop everything else
-A INPUT -j DROP

COMMIT

*nat
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]

# Redirect SSH traffic to Cowrie
-A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222

# Redirect Telnet traffic to Cowrie
-A PREROUTING -p tcp --dport 23 -j REDIRECT --to-port 2323

COMMIT
```

### UFW Alternative Configuration

```bash
# If using UFW instead of raw iptables
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH admin access
sudo ufw allow 22222/tcp

# Allow honeypot ports
sudo ufw allow 22/tcp
sudo ufw allow 23/tcp

# Enable UFW
sudo ufw enable
```

## SSH Security Configuration

### `/etc/ssh/sshd_config`

```bash
# SSH Daemon configuration for administrative access

# Change default port
Port 22222

# Security settings
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys

# Protocol and encryption
Protocol 2
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,hmac-sha2-256,hmac-sha2-512

# Connection settings
MaxAuthTries 3
MaxSessions 2
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2

# User restrictions
AllowUsers pi cowrie
DenyUsers root

# Logging
LogLevel VERBOSE
SyslogFacility AUTH

# Disable dangerous features
AllowAgentForwarding no
AllowTcpForwarding no
X11Forwarding no
PermitTunnel no
```

## Fail2Ban Configuration

### `/etc/fail2ban/jail.local`

```ini
[DEFAULT]
# Ban IP after 3 attempts for 24 hours
bantime = 86400
findtime = 600
maxretry = 3

# Ignore local networks
ignoreip = 127.0.0.1/8 ::1 192.168.0.0/16 10.0.0.0/8

[sshd]
enabled = true
port = 22222
filter = sshd
logpath = /var/log/auth.log
maxretry = 3

[cowrie]
enabled = true
port = 22,23
filter = cowrie
logpath = /home/cowrie/cowrie/var/log/cowrie/cowrie.log
maxretry = 5
```

### Fail2Ban Cowrie Filter (`/etc/fail2ban/filter.d/cowrie.conf`)

```ini
[Definition]
failregex = .*authentication attempt.*src_ip=<HOST>.*
ignoreregex =
```

## User Database Configuration

### `etc/userdb.txt`

```
# Format: username:uid:password
root:0:x:!root
admin:0:x:admin123
pi:1000:x:raspberry
user:1001:x:password
guest:1002:x:guest
test:1003:x:test123
ubuntu:1004:x:ubuntu
```

## Log Rotation Configuration

### `/etc/logrotate.d/cowrie`

```bash
/home/cowrie/cowrie/var/log/cowrie/*.log {
    daily
    missingok
    rotate 52
    compress
    delaycompress
    notifempty
    create 644 cowrie cowrie
    sharedscripts
    postrotate
        /bin/systemctl reload cowrie > /dev/null 2>&1 || true
    endscript
}

/home/cowrie/cowrie/var/log/cowrie/*.json {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 644 cowrie cowrie
}
```

## Systemd Service Configuration

### `/etc/systemd/system/cowrie.service`

```ini
[Unit]
Description=Cowrie SSH/Telnet Honeypot
Documentation=https://cowrie.readthedocs.io/
After=network.target
Wants=network.target

[Service]
Type=forking
User=cowrie
Group=cowrie
WorkingDirectory=/home/cowrie/cowrie
Environment=PATH=/home/cowrie/cowrie/cowrie-env/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/home/cowrie/cowrie/bin/cowrie start
ExecStop=/home/cowrie/cowrie/bin/cowrie stop
ExecReload=/home/cowrie/cowrie/bin/cowrie restart
StandardOutput=journal
StandardError=journal
SyslogIdentifier=cowrie

# Security settings
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/home/cowrie/cowrie/var

# Restart policy
Restart=on-failure
RestartSec=5
StartLimitBurst=3
StartLimitInterval=60

[Install]
WantedBy=multi-user.target
```

## Network Configuration

### Static IP Configuration (`/etc/dhcpcd.conf`)

```bash
# Static IP configuration for Raspberry Pi
interface eth0
static ip_address=192.168.1.100/24
static routers=192.168.1.1
static domain_name_servers=8.8.8.8 8.8.4.4

# Disable IPv6 if not needed
noipv6
```

## DShield Configuration

### DShield Client Setup

```bash
# DShield configuration file locations
/etc/dshield.ini       # Main configuration
/etc/dshield.sslca     # SSL certificate
/var/log/dshield/      # Log directory
```

### `/etc/dshield.ini`

```ini
[DShield]
# Your DShield account credentials
userid = YOUR_USER_ID
apikey = YOUR_API_KEY

# Honeypot identification
honeypotid = raspberry-pi-01

# Log submission settings
interval = 3600
batch_size = 100

# SSL settings
ssl_verify = true
ssl_ca_file = /etc/dshield.sslca

# Logging
debug = false
log_file = /var/log/dshield/dshield.log
```

## Monitoring Configuration

### Custom Monitoring Script (`/home/cowrie/scripts/monitor.sh`)

```bash
#!/bin/bash

# Honeypot monitoring script
LOG_DIR="/home/cowrie/cowrie/var/log/cowrie"
ALERT_EMAIL="admin@example.com"

# Check service status
if ! systemctl is-active --quiet cowrie; then
    echo "ALERT: Cowrie service is not running" | mail -s "Honeypot Alert" $ALERT_EMAIL
    systemctl restart cowrie
fi

# Check disk space
DISK_USAGE=$(df /home/cowrie | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -gt 80 ]; then
    echo "ALERT: Disk usage is at ${DISK_USAGE}%" | mail -s "Disk Space Alert" $ALERT_EMAIL
fi

# Check log file size
LOG_SIZE=$(du -m $LOG_DIR/cowrie.log | cut -f1)
if [ $LOG_SIZE -gt 100 ]; then
    echo "INFO: Log file is ${LOG_SIZE}MB, consider rotation" | mail -s "Log Size Info" $ALERT_EMAIL
fi

# Daily attack summary
ATTACKS_TODAY=$(grep "$(date +%Y-%m-%d)" $LOG_DIR/cowrie.log | grep "login attempt" | wc -l)
echo "Daily attack summary: $ATTACKS_TODAY login attempts" | mail -s "Daily Honeypot Report" $ALERT_EMAIL
```

## Backup Configuration

### Backup Script (`/home/cowrie/scripts/backup.sh`)

```bash
#!/bin/bash

# Backup honeypot configuration and logs
BACKUP_DIR="/backup/honeypot"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup directory
mkdir -p $BACKUP_DIR/$DATE

# Backup configuration files
cp -r /home/cowrie/cowrie/etc $BACKUP_DIR/$DATE/
cp /etc/iptables/rules.v4 $BACKUP_DIR/$DATE/
cp /etc/ssh/sshd_config $BACKUP_DIR/$DATE/

# Backup recent logs (last 7 days)
find /home/cowrie/cowrie/var/log/cowrie/ -name "*.log" -mtime -7 -exec cp {} $BACKUP_DIR/$DATE/ \;

# Compress backup
tar -czf $BACKUP_DIR/honeypot_backup_$DATE.tar.gz -C $BACKUP_DIR $DATE/
rm -rf $BACKUP_DIR/$DATE

# Keep only last 30 days of backups
find $BACKUP_DIR -name "honeypot_backup_*.tar.gz" -mtime +30 -delete
```

## Environment Variables

### System Environment (`/etc/environment`)

```bash
# Honeypot environment variables
COWRIE_HOME=/home/cowrie/cowrie
COWRIE_USER=cowrie
COWRIE_GROUP=cowrie
PYTHONPATH=/home/cowrie/cowrie/cowrie-env/lib/python3.9/site-packages
```

This configuration reference provides all the necessary settings to properly secure and operate your Raspberry Pi honeypot with Cowrie and DShield integration.