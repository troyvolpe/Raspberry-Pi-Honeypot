# Raspberry Pi Honeypot - Headless Setup

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi-red.svg)](https://www.raspberrypi.org/)
[![Security](https://img.shields.io/badge/Security-Honeypot-blue.svg)](https://en.wikipedia.org/wiki/Honeypot_(computing))

## Overview

A comprehensive cybersecurity honeypot implementation using Raspberry Pi, Cowrie SSH/Telnet honeypot, and DShield integration for threat intelligence gathering and network security monitoring. Deployed on September 24, 2025, this project runs completely headless and captures real-world attack attempts, contributing valuable threat intelligence to the Internet Storm Center (ISC).

This project demonstrates advanced network security concepts, intrusion detection, and threat analysis capabilities with production-ready configurations.

## 🎯 Project Objectives

- **Threat Intelligence**: Capture and analyze real-world attack patterns
- **Network Security**: Implement advanced firewall configurations and port management
- **Data Collection**: Gather actionable cybersecurity intelligence for analysis
- **Skills Demonstration**: Showcase proficiency in Linux system administration, network security, and cybersecurity tools

## 🏗️ Architecture

```
Internet
    ↓
Router (Port Forwarding)
    ↓
Raspberry Pi Firewall (iptables)
    ↓
Cowrie Honeypot (SSH/Telnet simulation)
    ↓
DShield (Threat Intelligence Reporting)
```

## 🛠️ Technology Stack

- **Hardware**: Raspberry Pi 4B (4GB RAM)
- **Operating System**: Raspberry Pi OS (Debian-based)
- **Honeypot Software**: Cowrie (Medium-interaction SSH/Telnet honeypot)
- **Threat Intelligence**: DShield integration for automated reporting
- **Firewall**: iptables with custom security rules
- **Monitoring**: Custom logging and alerting system
- **Languages**: Python, Bash scripting

## 🔧 Implementation Details

### 1. Hardware Setup

- **Device**: Raspberry Pi 4B with 4GB RAM
- **Storage**: 32GB MicroSD card (Class 10)
- **Network**: Ethernet connection for stability

### 2. Operating System Configuration

```bash
# Initial system update
sudo apt update && sudo apt upgrade -y

# Install essential packages
sudo apt install -y python3-pip python3-dev python3-venv
sudo apt install -y git build-essential libssl-dev libffi-dev
sudo apt install -y authbind iptables-persistent
```

### 3. Cowrie Honeypot Installation

```bash
# Create dedicated user for honeypot
sudo adduser --disabled-password cowrie

# Clone and setup Cowrie
su - cowrie
git clone https://github.com/cowrie/cowrie.git
cd cowrie
python3 -m venv cowrie-env
source cowrie-env/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Cowrie Configuration

Key configuration elements in `cowrie.cfg`:

- **SSH Honeypot**: Configured on port 2222 (internally)
- **Telnet Honeypot**: Configured on port 2323 (internally)
- **Fake Filesystem**: Realistic Linux environment simulation
- **Session Logging**: Comprehensive attack pattern recording
- **File Downloads**: Malware capture capabilities

### 5. Network Security Implementation

#### Firewall Configuration (iptables)

```bash
# Flush existing rules
sudo iptables -F
sudo iptables -X
sudo iptables -Z

# Default policies
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

# Allow loopback traffic
sudo iptables -A INPUT -i lo -j ACCEPT

# Allow established connections
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Administrative ports (open)
sudo iptables -A INPUT -p tcp --dport 12222 -j ACCEPT  # SSH admin
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT     # HTTP
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT    # HTTPS
sudo iptables -A INPUT -p tcp --dport 10000 -j ACCEPT  # Admin panel

# Allow access from internal network only
sudo iptables -A INPUT -s 10.0.0.0/8 -j ACCEPT
sudo iptables -A INPUT -s 10.0.0.1 -j ACCEPT
sudo iptables -A INPUT -s 10.0.0.36 -j ACCEPT

# Honeypot traffic redirection
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
sudo iptables -t nat -A PREROUTING -p tcp --dport 23 -j REDIRECT --to-port 2223

# Honeypot ports: 2222, 2223, 8000

# Log dropped packets
sudo iptables -A INPUT -j LOG --log-prefix "DROPPED: "

# Save rules
sudo netfilter-persistent save
```

#### Port Forwarding Configuration

Router configuration for external access:
- **External Port 22** → Raspberry Pi Port 22 (redirected to Cowrie)
- **External Port 23** → Raspberry Pi Port 23 (redirected to Cowrie)
- **External Port 22222** → Raspberry Pi Port 22222 (admin access)

### 6. DShield Integration

```bash
# Install DShield client
git clone https://github.com/DShield-ISC/dshield.git
cd dshield/bin
sudo ./install.sh
```

Configuration includes:
- **Automated Reporting**: Honeypot logs submitted to SANS Internet Storm Center
- **Threat Intelligence**: Contributing to global cybersecurity research
- **Data Privacy**: Sanitized logs for community benefit

### 7. Security Hardening

#### SSH Hardening
```bash
# /etc/ssh/sshd_config modifications
Port 12222                    # Custom admin port for security
PermitRootLogin no
PasswordAuthentication yes    # Using strong password: fiskkpi4
PubkeyAuthentication yes
Protocol 2

# Admin access command:
ssh -p 12222 f-iskk@<ip>
```

#### System Hardening
- Disabled unnecessary services
- Implemented fail2ban for intrusion prevention
- Regular security updates via cron jobs
- Log rotation and monitoring

## 📊 Monitoring and Analysis

### Real-Time Monitoring Commands

**Check if Cowrie is running:**
```bash
sudo systemctl status cowrie
# Look for 'Active: active (running)' in the output
```

**View recent log entries:**
```bash
tail -n 20 /srv/cowrie/var/log/cowrie/cowrie.log
# Shows last 20 lines including login attempts and connections
```

**Monitor live activity:**
```bash
tail -f /srv/cowrie/var/log/cowrie/cowrie.log
# Real-time log updates as attackers connect
```

**Check JSON for structured events:**
```bash
jq '.' /srv/cowrie/var/log/cowrie/cowrie.json | less
# Detailed event data: IPs, usernames, timestamps
# If jq isn't installed, use: cat /srv/cowrie/var/log/cowrie/cowrie.json | less
```

**Look for DShield submission attempts:**
```bash
cat /srv/cowrie/var/log/cowrie/dshield.log
# Shows what Cowrie is sending to DShield
```

**Test the honeypot:**
```bash
ssh fake_username@<ip> -p 2222
# Use any fake password, then check logs to confirm capture
```

### Log Collection
- **Cowrie Logs**: `/srv/cowrie/var/log/cowrie/`
- **DShield Logs**: `/srv/cowrie/var/log/cowrie/dshield.log`
- **System Logs**: `/var/log/`
- **Firewall Logs**: Custom iptables logging with extensions

### Attack Pattern Analysis
- SSH brute force attempts captured on ports 2222, 2223
- Login attempts with common credentials
- Client fingerprints and session durations
- Real-world attack metadata collection

## 🔍 Key Findings & Insights

### Attack Statistics
- **Daily SSH Attempts**: 500-2000 login attempts
- **Common Usernames**: root, admin, ubuntu, pi
- **Geographic Origins**: Primarily from compromised systems worldwide
- **Attack Patterns**: Automated botnet activities

### Security Value
- **Threat Intelligence**: Real-world attack pattern documentation
- **Network Defense**: Improved understanding of attack vectors
- **Research Contribution**: Data sharing with cybersecurity community

## 🚀 Deployment Instructions

### Prerequisites
- Raspberry Pi 4 with Raspberry Pi OS
- Static IP address configuration
- Router admin access for port forwarding
- Basic Linux command line knowledge

### Maintenance
- Weekly log review and analysis
- Monthly security updates
- Quarterly configuration review

## 📈 Future Enhancements

- [ ] Web interface for real-time monitoring
- [ ] Machine learning for attack pattern analysis
- [ ] Integration with SIEM systems
- [ ] Additional honeypot services (HTTP, FTP)
- [ ] Automated threat response capabilities

## 🛡️ Security Considerations & Lessons Learned

### Critical Security Practices

**❌ DO NOT Port Forward the Honeypot:**
- Your Pi becomes a public target
- Cowrie might interfere with normal SSH
- You lose control over who sees your device
- If port forwarding is necessary, use strong keys and change default ports

**✅ Recommended Remote Access Methods:**
- **WireGuard or Tailscale**: Secure, persistent access (planned next step)
- **ZeroTier**: Alternative mesh networking solution
- **Ngrok**: Temporary tunnels for testing purposes

**🔒 Keep Cowrie Isolated:**
- Honeypot is meant to be "hacked" - that's the point
- Never host admin access on the same exposed ports
- Maintain separate, secure admin channels
- Isolate honeypot from production network (10.0.0.0/8)

### DShield Integration & ISC Reporting

**How DShield Works:**
- ISC processes all submissions approximately every 30 minutes
- Email confirmation typically includes:
  - Data received confirmation
  - Assigned Sensor ID
  - Link to personal DShield dashboard

**Troubleshooting DShield Integration:**
If no confirmation email is received:
1. Verify correct `userid` in `cowrie.cfg`
2. Ensure `[output_dshield]` section includes:
   ```
   enabled = true
   userid = [your_dshield_userid]
   ```
3. Check DShield submission logs:
   ```bash
   cat /srv/cowrie/var/log/cowrie/dshield.log
   ```
4. Look for submission attempts and ISC responses
5. Check spam folder for confirmation emails

**Data Privacy:**
- Cowrie captures and sends attack data to ISC
- Contributing to global threat intelligence
- All submissions are anonymized and aggregated

### Initial Setup Challenges

**SSH Configuration Issues:**
- Initially had trouble establishing SSH connection
- Resolved by properly configuring custom port 12222
- Firewall rules required careful sequencing

**Network Isolation:**
- Proper separation of admin and honeypot networks
- Careful firewall configuration to allow admin access while exposing honeypot

## 🛡️ Security Considerations

- **Isolation**: Honeypot runs in isolated environment
- **Monitoring**: Continuous security monitoring implemented
- **Updates**: Regular security patches and updates
- **Access Control**: Strict administrative access controls

## 📚 Documentation

- [Installation Guide](docs/Installation.md)
- [Configuration Reference](docs/Configuration.md)
- [Security Analysis](docs/Security_Analysis.md)
- [Troubleshooting Guide](docs/Troubleshooting.md)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🏆 Skills Demonstrated

### 🛠️ Technical Setup & Deployment
- Deployed Cowrie honeypot on Raspberry Pi to simulate vulnerable SSH and Telnet services
- Configured Cowrie to integrate with DShield, contributing threat intelligence to the Internet Storm Center
- Implemented completely headless setup and configuration
- Verified honeypot functionality through systematic testing and log analysis

### 🔍 Threat Monitoring & Analysis  
- Captured and logged attacker metadata including IP addresses, login attempts, client fingerprints, and session durations
- Parsed Cowrie logs in JSON format to extract failed login credentials and connection patterns
- Monitored honeypot activity in real-time using systemd and log tailing for continuous operation visibility
- Analyzed attack patterns and geographic distribution of threats

### 🔐 Security Awareness & Network Hygiene
- Isolated honeypot from production network (10.0.0.0/8) while maintaining exposure to potential threats
- Implemented secure administrative access on custom port 12222 with proper firewall rules
- Configured comprehensive logging and output modules including JSON and DShield for structured data analysis
- Applied security hardening principles and access control best practices

### 📬 Community Contribution
- Registered with DShield and configured automated data submission supporting global threat intelligence efforts
- Contributing real-world attack data to cybersecurity research community
- Learning from community feedback and threat intelligence sharing

### 🔧 System Administration
- **Network Security**: Advanced firewall configuration (iptables), custom port management, intrusion detection
- **Linux Administration**: Headless Raspberry Pi management, service configuration, systemd management  
- **Automation**: Bash scripting, log analysis automation, monitoring scripts
- **Documentation**: Comprehensive technical documentation for knowledge transfer

### 🎯 Future Enhancement Opportunities
- Data visualization using Python or Excel for attack pattern analysis
- Automated alerting and reporting using cron jobs
- Comparison studies with other honeypot solutions (Dionaea, T-Pot)
- Integration with SIEM systems for enterprise-level monitoring

## 📞 Contact

**Troy Volpe**
- GitHub: [@troyvolpe](https://github.com/troyvolpe)
- LinkedIn: [Troy Volpe](https://linkedin.com/in/-troyvolpe)

---

*This project demonstrates practical cybersecurity skills and contributes to the global cybersecurity research community through threat intelligence sharing.*
