# Installation Guide

## Prerequisites

### Hardware Requirements
- Raspberry Pi 4B (recommended 4GB RAM)
- MicroSD card (32GB minimum, Class 10)
- Ethernet cable for stable network connection
- Official Raspberry Pi power supply

### Network Requirements
- Static IP address capability
- Router with port forwarding support
- Internet connection with public IP (or dynamic DNS)

## Step-by-Step Installation

### 1. Raspberry Pi OS Setup

```bash
# Download and flash Raspberry Pi OS
# Use Raspberry Pi Imager: https://rpi.org/imager

# First boot configuration (headless setup)
sudo raspi-config
# Enable SSH
# Set timezone
# Expand filesystem
# Create admin user: pi with password: password

# Configure static IP
sudo nano /etc/dhcpcd.conf
# Add:
# interface eth0
# static ip_address=<ip>/24
# static routers=10.0.0.1
# static domain_name_servers=10.0.0.1
```

### 2. System Preparation

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install dependencies
sudo apt install -y \
    python3-pip \
    python3-dev \
    python3-venv \
    git \
    build-essential \
    libssl-dev \
    libffi-dev \
    authbind \
    iptables-persistent \
    fail2ban \
    ufw \
    jq

# Configure SSH for admin access
sudo nano /etc/ssh/sshd_config
# Modify:
# Port 12222
# PermitRootLogin no
# PasswordAuthentication yes

sudo systemctl restart ssh

# Test SSH access from admin workstation:
# ssh -p 12222 pi@<ip>

# Install additional security tools
sudo apt install -y \
    logrotate \
    rsyslog \
    cron \
    htop \
    netstat-nat
```

### 3. User and Security Setup

```bash
# Admin user already configured (pi) during initial setup
# No additional user creation needed for this deployment

# Configure fail2ban for additional security
sudo systemctl enable fail2ban
sudo systemctl start fail2ban

# Set up firewall with specific rules for this deployment
sudo ufw enable
sudo ufw logging on

# Administrative ports (open to internal network)
sudo ufw allow from 10.0.0.0/8 to any port 12222 comment 'SSH Admin'
sudo ufw allow from 10.0.0.1 to any port 12222 comment 'Gateway SSH'
sudo ufw allow from 10.0.0.36 to any port 12222 comment 'Admin Workstation SSH'

# Web admin ports
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw allow 10000/tcp comment 'Admin Panel'

# Verify SSH access still works:
# ssh -p 12222 pi@<ip>
```

### 4. Cowrie Honeypot Installation

```bash
# Switch to cowrie user
sudo su - cowrie

# Clone Cowrie repository
git clone https://github.com/cowrie/cowrie.git
cd cowrie

# Create virtual environment
python3 -m venv cowrie-env
source cowrie-env/bin/activate

# Install requirements
pip install --upgrade pip
pip install --upgrade setuptools
pip install -r requirements.txt

# Create configuration file
cp etc/cowrie.cfg.dist etc/cowrie.cfg
```

### 5. Cowrie Configuration

```bash
# Edit configuration file
nano etc/cowrie.cfg

# Key configurations for this deployment:
[honeypot]
hostname = raspberrypi
listen_endpoints = tcp:2222:interface=0.0.0.0
ssh_version_string = SSH-2.0-OpenSSH_7.4p1

[telnet]
enabled = true
listen_endpoints = tcp:2223:interface=0.0.0.0

# Additional honeypot service on port 8000
[output_dshield]
enabled = true
userid = YOUR_DSHIELD_USER_ID
auth_key = YOUR_DSHIELD_AUTH_KEY
batch_size = 100

[output_jsonlog]
enabled = true

# Network isolation configuration:
# Disable honeypot for admin IPs: 10.0.0.0/8, 10.0.0.1, 10.0.0.36
# Honeypot ports: 2222, 2223, 8000
logfile = var/log/cowrie/cowrie.json
```

### 6. Firewall Configuration

```bash
# Configure iptables rules
sudo nano /etc/iptables/rules.v4

# Add comprehensive firewall rules:
*filter
:INPUT DROP [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]

# Loopback interface
-A INPUT -i lo -j ACCEPT

# Established connections
-A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# SSH access (admin port)
-A INPUT -p tcp --dport 22222 -j ACCEPT

# Allow ICMP ping
-A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Log dropped packets
-A INPUT -j LOG --log-prefix "DROPPED: " --log-level 4

COMMIT

*nat
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]

# Redirect SSH traffic to honeypot
-A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222

# Redirect Telnet traffic to honeypot
-A PREROUTING -p tcp --dport 23 -j REDIRECT --to-port 2323

COMMIT
```

### 7. Port Binding Configuration

```bash
# Configure authbind for non-root port binding
sudo touch /etc/authbind/byport/22
sudo touch /etc/authbind/byport/23
sudo chown cowrie:cowrie /etc/authbind/byport/22
sudo chown cowrie:cowrie /etc/authbind/byport/23
sudo chmod 755 /etc/authbind/byport/22
sudo chmod 755 /etc/authbind/byport/23
```

### 8. DShield Integration

```bash
# Install DShield client
cd /opt
sudo git clone https://github.com/DShield-ISC/dshield.git
cd dshield/bin

# Run installation script
sudo ./install.sh

# Follow prompts to configure:
# - DShield user ID
# - Authentication key
# - Log directories
```

### 9. System Services Setup

```bash
# Create systemd service for Cowrie
sudo nano /etc/systemd/system/cowrie.service

[Unit]
Description=Cowrie SSH/Telnet Honeypot
After=network.target

[Service]
Type=forking
User=cowrie
Group=cowrie
WorkingDirectory=/home/cowrie/cowrie
ExecStart=/home/cowrie/cowrie/bin/cowrie start
ExecStop=/home/cowrie/cowrie/bin/cowrie stop
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target

# Enable and start service
sudo systemctl enable cowrie
sudo systemctl start cowrie
```

### 10. Log Rotation Setup

```bash
# Configure log rotation
sudo nano /etc/logrotate.d/cowrie

/home/cowrie/cowrie/var/log/cowrie/*.log {
    daily
    missingok
    rotate 52
    compress
    delaycompress
    notifempty
    create 644 cowrie cowrie
    postrotate
        systemctl reload cowrie
    endscript
}
```

### 11. Router Configuration

Access your router's admin interface and configure:

1. **Port Forwarding Rules:**
   - External Port 22 → Raspberry Pi IP:22
   - External Port 23 → Raspberry Pi IP:23
   - External Port 22222 → Raspberry Pi IP:22222 (admin access)

2. **DMZ/Firewall Settings:**
   - Place Raspberry Pi in DMZ (optional)
   - Configure firewall rules as needed

### 12. Monitoring Setup & Verification

```bash\n# Essential monitoring commands for this deployment:\n\n# 1. Check if Cowrie is running\nsudo systemctl status cowrie\n# Look for 'Active: active (running)' in the output\n\n# 2. View recent log entries\ntail -n 20 /srv/cowrie/var/log/cowrie/cowrie.log\n# Shows last 20 lines including login attempts and connections\n\n# 3. Monitor live activity\ntail -f /srv/cowrie/var/log/cowrie/cowrie.log\n# Real-time log updates as attackers connect\n\n# 4. Check JSON for structured events\njq '.' /srv/cowrie/var/log/cowrie/cowrie.json | less\n# Detailed event data: IPs, usernames, timestamps\n# If jq isn't installed: cat /srv/cowrie/var/log/cowrie/cowrie.json | less\n\n# 5. Look for DShield submission attempts\ncat /srv/cowrie/var/log/cowrie/dshield.log\n# Shows what Cowrie is sending to DShield\n\n# 6. Test the honeypot functionality\nssh fake_username@<ip> -p 2222\n# Use any fake password, then check logs to confirm capture\n```\n\n### Initial Setup Troubleshooting\n\n**Issue: SSH Connection Problems**\n- Initially had trouble establishing SSH connection to Pi\n- **Solution**: Verify SSH service is running on correct port (12222)\n- **Solution**: Check firewall rules allow access from admin IPs\n- **Test**: `ssh -p 12222 pi@<ip>`\n\n**Issue: DShield Integration**\n- Ensure correct userid in cowrie.cfg\n- Verify [output_dshield] section is properly configured\n- Check for submission attempts in dshield.log\n- ISC processes submissions every ~30 minutes\n\n### 12. Monitoring Setup

```bash
# Install monitoring tools
sudo apt install -y htop iotop netstat

# Create monitoring script
nano /home/cowrie/monitor.sh

#!/bin/bash
# Basic monitoring script
echo "=== Cowrie Status ==="
systemctl status cowrie

echo "=== Active Connections ==="
netstat -tulpn | grep -E ':(22|23|2222|2323)'

echo "=== Recent Attacks ==="
tail -20 /home/cowrie/cowrie/var/log/cowrie/cowrie.log

# Make executable
chmod +x /home/cowrie/monitor.sh
```

## Verification Steps

### 1. Test Honeypot Functionality

```bash
# Test SSH honeypot
ssh -p 22 localhost
# Should connect to Cowrie honeypot

# Test external connectivity
ssh -p 22 YOUR_PUBLIC_IP
# Should connect from external network
```

### 2. Verify Logging

```bash
# Check log files
ls -la /home/cowrie/cowrie/var/log/cowrie/
tail -f /home/cowrie/cowrie/var/log/cowrie/cowrie.log
```

### 3. Test Firewall Rules

```bash
# Verify iptables rules
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v
```

## Troubleshooting

### Common Issues

1. **Permission Errors:**
   ```bash
   sudo chown -R cowrie:cowrie /home/cowrie/cowrie/
   ```

2. **Port Binding Issues:**
   ```bash
   sudo authbind --deep /home/cowrie/cowrie/bin/cowrie start
   ```

3. **Firewall Blocking Admin Access:**
   ```bash
   sudo iptables -I INPUT 1 -p tcp --dport 22222 -j ACCEPT
   ```

4. **Service Not Starting:**
   ```bash
   sudo journalctl -u cowrie -f
   ```

## Security Checklist

- [ ] Default passwords changed
- [ ] SSH key authentication configured
- [ ] Firewall rules implemented
- [ ] DShield reporting configured
- [ ] Log rotation enabled
- [ ] System updates automated
- [ ] Monitoring scripts deployed
- [ ] Router security configured

## Next Steps

After successful installation:
1. Monitor initial attack patterns
2. Configure alerting systems
3. Set up regular maintenance schedules
4. Review and analyze collected data
5. Implement additional security measures