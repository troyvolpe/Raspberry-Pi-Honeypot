# Troubleshooting Guide\n\n## Real-World Issues Encountered During Deployment\n\n### Initial SSH Connection Problems (September 24, 2025)\n\n**Issue**: \"Had trouble ssh into it at first\"\n\n**Symptoms**:\n- Unable to establish SSH connection to Raspberry Pi\n- Connection timeouts or refused connections\n- Headless setup making diagnostics challenging\n\n**Root Causes & Solutions**:\n\n1. **SSH Service Not Running**\n   ```bash\n   # Check SSH service status\n   sudo systemctl status ssh\n   \n   # If not running, start it\n   sudo systemctl enable ssh\n   sudo systemctl start ssh\n   ```\n\n2. **Wrong Port Configuration**\n   ```bash\n   # Verify SSH is listening on correct port (12222)\n   sudo netstat -tlnp | grep :12222\n   \n   # Check sshd_config\n   sudo nano /etc/ssh/sshd_config\n   # Ensure: Port 12222\n   \n   # Restart SSH after changes\n   sudo systemctl restart ssh\n   ```\n\n3. **Firewall Blocking Connections**\n   ```bash\n   # Check if UFW is blocking\n   sudo ufw status\n   \n   # Allow SSH from admin IPs\n   sudo ufw allow from 10.0.0.36 to any port 12222\n   sudo ufw allow from 10.0.0.0/8 to any port 12222\n   ```\n\n4. **Network Configuration Issues**\n   ```bash\n   # Verify static IP is properly set\n   ip addr show eth0\n   \n   # Check if Pi is reachable\n   ping <ip>\n   \n   # Verify from router: ssh -p 12222 pi@<ip> \n   ```\n\n**Final Working Configuration**:\n- SSH Port: 12222\n- Username: pi\n- Password: password\n- IP Address: <ip>\n- Access Command: `ssh -p 12222 pi@<ip>`\n\n## Common Issues and Solutions\n\nThis guide covers the most frequently encountered issues when setting up and maintaining the Raspberry Pi honeypot system.

## Table of Contents

1. [Installation Issues](#installation-issues)
2. [Cowrie Service Problems](#cowrie-service-problems)
3. [Network and Firewall Issues](#network-and-firewall-issues)
4. [Authentication and Access Problems](#authentication-and-access-problems)
5. [Logging and Monitoring Issues](#logging-and-monitoring-issues)
6. [Performance Problems](#performance-problems)
7. [DShield Integration Issues](#dshield-integration-issues)
8. [System Maintenance](#system-maintenance)

## Installation Issues

### 1. Python Environment Problems

**Issue**: Virtual environment creation fails
```bash
Error: Could not create virtual environment
```

**Solution**:
```bash
# Ensure Python3 and venv are installed
sudo apt update
sudo apt install python3 python3-pip python3-venv python3-dev

# Create virtual environment with full path
cd /home/cowrie
python3 -m venv cowrie/cowrie-env

# If still failing, try with specific Python version
python3.9 -m venv cowrie/cowrie-env
```

### 2. Dependency Installation Failures

**Issue**: Package installation errors during pip install
```bash
Error: Failed building wheel for cryptography
```

**Solution**:
```bash
# Install system dependencies
sudo apt install build-essential libssl-dev libffi-dev python3-dev

# Upgrade pip and setuptools
pip install --upgrade pip setuptools wheel

# Install dependencies individually if needed
pip install --upgrade cryptography
pip install --upgrade twisted
```

### 3. Permission Errors

**Issue**: Permission denied when creating files/directories
```bash
Permission denied: '/home/cowrie/cowrie/var/log'
```

**Solution**:
```bash
# Fix ownership
sudo chown -R cowrie:cowrie /home/cowrie/

# Set proper permissions
chmod 755 /home/cowrie/cowrie/
chmod 644 /home/cowrie/cowrie/etc/cowrie.cfg
chmod 755 /home/cowrie/cowrie/var/log/
```

## Cowrie Service Problems

### 1. Service Won't Start

**Issue**: Cowrie service fails to start
```bash
sudo systemctl status cowrie
● cowrie.service - Cowrie SSH/Telnet Honeypot
   Active: failed (Result: exit-code)
```

**Diagnosis Steps**:
```bash
# Check detailed logs
sudo journalctl -u cowrie -f

# Check Cowrie logs directly
tail -f /home/cowrie/cowrie/var/log/cowrie/cowrie.log

# Test manual start
sudo -u cowrie /home/cowrie/cowrie/bin/cowrie start
```

**Common Solutions**:

1. **Configuration Error**:
   ```bash
   # Validate configuration
   sudo -u cowrie /home/cowrie/cowrie/bin/cowrie checkconfig
   ```

2. **Port Binding Issues**:
   ```bash
   # Check if ports are already in use
   netstat -tulpn | grep -E ':(22|23|2222|2323)'
   
   # Configure authbind if needed
   sudo touch /etc/authbind/byport/22
   sudo chown cowrie:cowrie /etc/authbind/byport/22
   sudo chmod 755 /etc/authbind/byport/22
   ```

3. **Python Environment Issues**:
   ```bash
   # Recreate virtual environment
   rm -rf /home/cowrie/cowrie/cowrie-env
   cd /home/cowrie/cowrie
   python3 -m venv cowrie-env
   source cowrie-env/bin/activate
   pip install -r requirements.txt
   ```

### 2. Service Stops Unexpectedly

**Issue**: Cowrie service stops running after some time

**Diagnosis**:
```bash
# Check system logs
sudo journalctl -u cowrie --since "1 hour ago"

# Check system resources
htop
df -h
free -h
```

**Solutions**:

1. **Memory Issues**:
   ```bash
   # Add swap space
   sudo fallocate -l 2G /swapfile
   sudo chmod 600 /swapfile
   sudo mkswap /swapfile
   sudo swapon /swapfile
   echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
   ```

2. **Log Rotation**:
   ```bash
   # Implement log rotation
   sudo nano /etc/logrotate.d/cowrie
   ```

3. **Service Restart on Failure**:
   ```bash
   # Add to systemd service file
   [Service]
   Restart=on-failure
   RestartSec=5
   StartLimitBurst=3
   ```

## Network and Firewall Issues

### 1. External Connections Failing

**Issue**: Cannot connect to honeypot from external networks

**Diagnosis Steps**:
```bash
# Test local connectivity
ssh -p 2222 localhost
telnet localhost 2323

# Check iptables rules
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v

# Check port forwarding
netstat -tulpn | grep -E ':(22|23)'
```

**Solutions**:

1. **Router Port Forwarding**:
   - Verify router configuration
   - Check public IP address
   - Test port forwarding with online tools

2. **Firewall Rules**:
   ```bash
   # Reset and reconfigure iptables
   sudo iptables -F
   sudo iptables -t nat -F
   
   # Apply correct rules
   sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
   sudo iptables -t nat -A PREROUTING -p tcp --dport 23 -j REDIRECT --to-port 2323
   
   # Save rules
   sudo netfilter-persistent save
   ```

3. **ISP Blocking**:
   - Some ISPs block port 22/23
   - Consider using alternative ports
   - Contact ISP for clarification

### 2. Administrative Access Issues

**Issue**: Cannot access Raspberry Pi for administration

**Emergency Access**:
```bash
# Physical access with keyboard/monitor
# Or use alternative network interface (WiFi if using Ethernet)

# Check SSH service
sudo systemctl status ssh

# Reset SSH configuration
sudo systemctl restart ssh

# Check firewall rules for admin port
sudo iptables -L | grep 22222
```

**Solutions**:
```bash
# Allow emergency access
sudo iptables -I INPUT 1 -p tcp --dport 22222 -j ACCEPT

# If using UFW
sudo ufw allow 22222/tcp

# Reset SSH to default configuration temporarily
sudo cp /etc/ssh/sshd_config.backup /etc/ssh/sshd_config
sudo systemctl restart ssh
```

## Authentication and Access Problems

### 1. SSH Key Authentication Failing

**Issue**: Cannot login with SSH keys

**Diagnosis**:
```bash
# Test SSH connection with verbose output
ssh -vvv -p 22222 -i ~/.ssh/id_rsa user@hostname

# Check SSH server logs
sudo tail -f /var/log/auth.log

# Verify key permissions
ls -la ~/.ssh/
```

**Solutions**:
```bash
# Fix SSH key permissions
chmod 700 ~/.ssh/
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
chmod 644 ~/.ssh/authorized_keys

# Regenerate SSH keys if needed
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Copy public key to server
ssh-copy-id -p 22222 user@hostname
```

### 2. User Account Issues

**Issue**: User account problems or lockouts

**Solutions**:
```bash
# Reset user password (if needed)
sudo passwd cowrie

# Check user account status
sudo chage -l cowrie

# Unlock account if locked
sudo usermod -U cowrie

# Add user to necessary groups
sudo usermod -aG sudo cowrie
```

## Logging and Monitoring Issues

### 1. Missing or Incomplete Logs

**Issue**: Cowrie logs are missing or incomplete

**Diagnosis**:
```bash
# Check log directory permissions
ls -la /home/cowrie/cowrie/var/log/cowrie/

# Verify Cowrie configuration
grep -i log /home/cowrie/cowrie/etc/cowrie.cfg

# Check disk space
df -h /home/cowrie/
```

**Solutions**:
```bash
# Fix log directory permissions
sudo chown -R cowrie:cowrie /home/cowrie/cowrie/var/log/
chmod 755 /home/cowrie/cowrie/var/log/cowrie/

# Create missing log files
sudo -u cowrie touch /home/cowrie/cowrie/var/log/cowrie/cowrie.log
sudo -u cowrie touch /home/cowrie/cowrie/var/log/cowrie/cowrie.json

# Restart Cowrie service
sudo systemctl restart cowrie
```

### 2. Log Rotation Problems

**Issue**: Logs growing too large or rotation failing

**Solutions**:
```bash
# Manual log rotation
sudo logrotate -f /etc/logrotate.d/cowrie

# Check logrotate configuration
sudo logrotate -d /etc/logrotate.d/cowrie

# Fix logrotate permissions
sudo chown root:root /etc/logrotate.d/cowrie
sudo chmod 644 /etc/logrotate.d/cowrie
```

## Performance Problems

### 1. High CPU Usage

**Issue**: Raspberry Pi shows high CPU usage

**Diagnosis**:
```bash
# Monitor processes
htop
top

# Check Cowrie process specifically
ps aux | grep cowrie

# Monitor system load
uptime
iostat 1 5
```

**Solutions**:
```bash
# Limit concurrent connections
nano /home/cowrie/cowrie/etc/cowrie.cfg
# Set: max_concurrent_connections = 10

# Implement connection throttling
sudo iptables -A INPUT -p tcp --dport 22 -m limit --limit 10/minute -j ACCEPT

# Monitor and kill excessive processes if needed
sudo pkill -f "excessive_process"
```

### 2. Memory Issues

**Issue**: Out of memory errors or high memory usage

**Solutions**:
```bash
# Add swap space (if not already done)
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Monitor memory usage
free -h
cat /proc/meminfo

# Clear system caches
sudo sync
echo 3 | sudo tee /proc/sys/vm/drop_caches
```

### 3. Storage Issues

**Issue**: Running out of disk space

**Solutions**:
```bash
# Check disk usage
df -h
du -sh /home/cowrie/cowrie/var/log/

# Clean up old logs
find /home/cowrie/cowrie/var/log/ -name "*.log.*" -mtime +30 -delete

# Compress old logs
gzip /home/cowrie/cowrie/var/log/cowrie/*.log.1

# Move logs to external storage
rsync -av /home/cowrie/cowrie/var/log/ user@backup_server:/backup/honeypot/
```

## DShield Integration Issues\n\n### Understanding DShield Operation\n\n**How DShield Works**:\n- ISC processes all submissions approximately every 30 minutes\n- Email confirmation typically includes:\n  - Data received confirmation\n  - Assigned Sensor ID\n  - Link to personal DShield dashboard\n- Cowrie captures data and sends it to DShield automatically\n\n### 1. No Email Confirmation from ISC\n\n**Issue**: Expected confirmation email not received after setup\n\n**Systematic Troubleshooting**:\n\n1. **Check Cowrie Configuration**\n   ```bash\n   # Verify correct userid in cowrie.cfg\n   grep -A 5 \"\\[output_dshield\\]\" /srv/cowrie/etc/cowrie.cfg\n   \n   # Should show:\n   # [output_dshield]\n   # enabled = true\n   # userid = [your_dshield_userid]\n   ```\n\n2. **Verify DShield Output Module**\n   ```bash\n   # Check if DShield output is properly enabled\n   cat /srv/cowrie/etc/cowrie.cfg | grep -A 3 output_dshield\n   \n   # Ensure it includes:\n   # enabled = true\n   # userid = [dshield userid]\n   ```\n\n3. **Check DShield Submission Logs**\n   ```bash\n   # Look for DShield submission attempts\n   cat /srv/cowrie/var/log/cowrie/dshield.log\n   \n   # Should show submission attempts and responses from ISC\n   # If file doesn't exist, DShield output may not be working\n   ```\n\n4. **Check Email Spam Folder**\n   - ISC confirmation emails sometimes go to spam\n   - Check for emails from noreply@dshield.org\n   - Look for subject lines containing \"DShield\" or \"Sensor\"\n\n### 2. DShield Log File Issues\n\n**Issue**: dshield.log file missing or empty\n\n**Diagnosis**:\n```bash\n# Check if Cowrie is generating DShield output\nls -la /srv/cowrie/var/log/cowrie/\n\n# Look for dshield.log file\n# If missing, DShield output module isn't working\n\n# Check Cowrie service status\nsudo systemctl status cowrie\n\n# Review Cowrie startup logs\njournalctl -u cowrie -f\n```\n\n**Solutions**:\n```bash\n# Restart Cowrie service\nsudo systemctl restart cowrie\n\n# Test DShield connectivity manually\ncurl -v https://isc.sans.edu/api/\n\n# Verify DShield module is loaded in Cowrie\ntail -f /srv/cowrie/var/log/cowrie/cowrie.log | grep -i dshield\n```\n\n### 3. DShield Authentication Failing

**Issue**: Cannot authenticate with DShield service

**Diagnosis**:
```bash
# Check DShield configuration
cat /etc/dshield.ini

# Test DShield connectivity
curl -v https://isc.sans.edu/api/

# Check DShield logs
tail -f /var/log/dshield/dshield.log
```

**Solutions**:
```bash
# Verify credentials
nano /etc/dshield.ini
# Check userid and auth_key

# Test manual submission
/opt/dshield/bin/send_logs.py --test

# Regenerate API key from DShield portal
# Update configuration with new credentials
```

### 2. Log Submission Failures

**Issue**: Logs not being submitted to DShield

**Solutions**:
```bash
# Check network connectivity
ping isc.sans.edu

# Verify log format
head -10 /home/cowrie/cowrie/var/log/cowrie/cowrie.log

# Manual log submission test
/opt/dshield/bin/submit_logs.py /home/cowrie/cowrie/var/log/cowrie/cowrie.log

# Check DShield service status
sudo systemctl status dshield
```

## System Maintenance

### 1. Regular Maintenance Tasks

**Weekly Tasks**:
```bash
#!/bin/bash
# Weekly maintenance script

# Update system packages
sudo apt update && sudo apt upgrade -y

# Check disk space
df -h

# Rotate logs manually if needed
sudo logrotate -f /etc/logrotate.d/cowrie

# Backup configuration
tar -czf /backup/cowrie_config_$(date +%Y%m%d).tar.gz /home/cowrie/cowrie/etc/

# Check service status
systemctl status cowrie
systemctl status ssh
```

**Monthly Tasks**:
```bash
#!/bin/bash
# Monthly maintenance script

# Security updates
sudo apt update && sudo apt full-upgrade -y

# Clean package cache
sudo apt autoremove -y
sudo apt autoclean

# Check log integrity
find /home/cowrie/cowrie/var/log/ -name "*.log" -exec wc -l {} \;

# Performance analysis
iostat -x 1 5 > /tmp/iostat_$(date +%Y%m%d).log
```

### 2. Backup and Recovery

**Backup Script**:
```bash
#!/bin/bash
# Comprehensive backup script

BACKUP_DIR="/backup/honeypot"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup directory
mkdir -p $BACKUP_DIR/$DATE

# Backup configurations
cp -r /home/cowrie/cowrie/etc $BACKUP_DIR/$DATE/
cp /etc/iptables/rules.v4 $BACKUP_DIR/$DATE/
cp /etc/ssh/sshd_config $BACKUP_DIR/$DATE/
cp /etc/dshield.ini $BACKUP_DIR/$DATE/

# Backup logs (last 7 days)
find /home/cowrie/cowrie/var/log/cowrie/ -name "*.log*" -mtime -7 -exec cp {} $BACKUP_DIR/$DATE/ \;

# Create archive
tar -czf $BACKUP_DIR/backup_$DATE.tar.gz -C $BACKUP_DIR $DATE/
rm -rf $BACKUP_DIR/$DATE

echo "Backup completed: $BACKUP_DIR/backup_$DATE.tar.gz"
```

**Recovery Procedures**:
```bash
# Restore from backup
BACKUP_FILE="backup_20231206_120000.tar.gz"
cd /backup/honeypot/
tar -xzf $BACKUP_FILE

# Restore configuration
sudo cp backup_*/etc/* /home/cowrie/cowrie/etc/
sudo cp backup_*/rules.v4 /etc/iptables/
sudo cp backup_*/sshd_config /etc/ssh/

# Restart services
sudo systemctl restart cowrie
sudo systemctl restart ssh
```

## Emergency Procedures

### 1. Complete System Reset

If the system becomes completely unresponsive:

```bash
# Emergency reset procedure
# 1. Physical reboot of Raspberry Pi
# 2. Boot into recovery mode if possible
# 3. Reset network configuration
# 4. Restore from last known good backup
# 5. Reconfigure all services
```

### 2. Security Incident Response

If the honeypot itself is compromised:

```bash
# Incident response checklist
# 1. Isolate the system from network
# 2. Preserve logs and evidence
# 3. Analyze attack vectors
# 4. Rebuild system from scratch
# 5. Implement additional security measures
# 6. Document lessons learned
```

## Getting Help

### 1. Log Analysis

When reporting issues, always include:
- Relevant log excerpts
- System configuration details
- Steps to reproduce the problem
- Expected vs. actual behavior

### 2. Community Resources

- **Cowrie GitHub**: https://github.com/cowrie/cowrie
- **DShield Forums**: https://isc.sans.edu/forums/
- **Raspberry Pi Community**: https://www.raspberrypi.org/forums/

### 3. Professional Support

For critical issues or professional deployment:
- Consider hiring cybersecurity consultants
- Engage with managed security service providers
- Consult with academic research institutions

---
*This troubleshooting guide is based on common issues encountered during honeypot deployment and maintenance. Always test solutions in a safe environment before applying to production systems.*