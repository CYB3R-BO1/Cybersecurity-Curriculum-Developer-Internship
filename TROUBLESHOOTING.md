# Troubleshooting Guide - Network IDS Project

## 🔧 Common Issues and Solutions

This comprehensive troubleshooting guide addresses the most frequently encountered problems during the Network Intrusion Detection System project. Keep this guide handy while working through the project phases.

---

## 🚀 Quick Reference

**Before asking for help, try these first:**

1. Restart both VMs and try again
2. Check network settings in VirtualBox
3. Verify all commands are run with `sudo` when required
4. Ensure VMs have sufficient RAM allocated (4GB for Kali, 2GB for Ubuntu)
5. Check that both VMs are on the same Internal Network

---

## 📋 Table of Contents

1. [VM Setup and Installation Issues](#vm-setup-and-installation-issues)
2. [Network Configuration Problems](#network-configuration-problems)
3. [Ubuntu Server Configuration](#ubuntu-server-configuration)
4. [Kali Linux Network Issues](#kali-linux-network-issues)
5. [Suricata Installation and Configuration](#suricata-installation-and-configuration)
6. [Log Monitoring and Alerts](#log-monitoring-and-alerts)
7. [Attack Simulation Issues](#attack-simulation-issues)
8. [Performance and Resource Problems](#performance-and-resource-problems)
9. [Advanced Troubleshooting](#advanced-troubleshooting)

---

## 🖥️ VM Setup and Installation Issues

### Q: "VirtualBox won't start or install properly"

**Solution:**

1. **Enable Virtualization in BIOS:**

   - Restart computer and enter BIOS/UEFI settings
   - Look for "Intel VT-x" or "AMD-V" and enable it
   - Save and exit BIOS

2. **Disable Hyper-V (Windows):**

   ```cmd
   # Run as Administrator in CMD
   bcdedit /set hypervisorlaunchtype off
   # Restart computer
   ```

3. **Check system requirements:**
   - Minimum 8GB RAM (16GB recommended)
   - 64-bit operating system
   - Hardware virtualization support

### Q: "Cannot import Kali Linux OVA file"

**Solution:**

1. **Re-download the OVA file** - corruption during download is common
2. **Check file integrity:**
   - Verify SHA256 hash from Kali website
   - Use a different mirror if hash doesn't match
3. **Import with modified settings:**
   - Reduce RAM allocation during import
   - Change storage controller type if needed

### Q: "VMs are extremely slow or unresponsive"

**Solution:**

1. **Increase RAM allocation:**
   - Kali Linux: 4GB minimum (6GB recommended)
   - Ubuntu Server: 2GB minimum (4GB recommended)
2. **Enable hardware acceleration:**
   - VM Settings → System → Acceleration → Enable VT-x/AMD-V
3. **Allocate more CPU cores:**
   - VM Settings → System → Processor → 2+ cores

---

## 🌐 Network Configuration Problems

### Q: "VMs cannot ping each other"

**A: This is the most common issue. Follow these steps:**

1. **Verify Network Settings in VirtualBox:**

   ```
   Both VMs should have:
   - Adapter 1: Internal Network
   - Name: "SecurityLab" (same name for both)
   - NOT "NAT" or "Bridged"
   ```

2. **Check IP configuration on both VMs:**

   ```bash
   # On both Kali and Ubuntu
   ip addr show
   # Should show your configured IPs (192.168.100.10 and 192.168.100.20)
   ```

3. **Restart network services:**

   ```bash
   # On Kali
   sudo systemctl restart networking

   # On Ubuntu
   sudo netplan apply
   sudo systemctl restart systemd-networkd
   ```

### Q: "My Kali VM is set to NAT and has no internet when I change it"

**Solution:**

1. **Dual Network Setup (Recommended):**
   - Adapter 1: NAT (for internet access)
   - Adapter 2: Internal Network "SecurityLab" (for lab communication)
2. **Configure both interfaces in Kali:**

   ```bash
   # Check available interfaces
   ip link show

   # Configure internal network interface (usually eth1)
   sudo nano /etc/network/interfaces
   ```

   Add:

   ```
   # Internal network interface
   auto eth1
   iface eth1 inet static
   address 192.168.100.10
   netmask 255.255.255.0
   ```

3. **Bring up the interface:**
   ```bash
   sudo ifup eth1
   ```

### Q: "Error: ipv4: address not found when running ifdown/ifup"

**Solution:**

1. **Check interface names first:**

   ```bash
   ip link show
   # Note the actual interface names (might be enp0s3, enp0s8, etc.)
   ```

2. **Use correct interface name:**

   ```bash
   # Replace eth1 with actual interface name
   sudo ifdown enp0s8 && sudo ifup enp0s8
   ```

3. **Alternative approach:**
   ```bash
   # Restart networking service instead
   sudo systemctl restart networking
   ```

---

## 🐧 Ubuntu Server Configuration

### Q: "Ubuntu Server opens like a terminal, what should I type?"

**A: This is normal! Ubuntu Server has no GUI. Here's what to do:**

1. **First login:**

   - Username: [what you created during installation]
   - Password: [what you set during installation]

2. **Initial setup commands:**

   ```bash
   # Update system
   sudo apt update && sudo apt upgrade -y

   # Check network interface
   ip addr show

   # Install SSH server if not installed
   sudo apt install openssh-server -y
   ```

3. **Configure network (if needed):**
   ```bash
   # Edit netplan configuration
   sudo nano /etc/netplan/00-installer-config.yaml
   ```

### Q: "SSH service not found or won't start"

**Solution:**

1. **Install OpenSSH server:**

   ```bash
   sudo apt update
   sudo apt install openssh-server -y
   ```

2. **Start and enable SSH service:**

   ```bash
   sudo systemctl start ssh
   sudo systemctl enable ssh
   sudo systemctl status ssh
   ```

3. **If still not working:**

   ```bash
   # Check if SSH is listening
   sudo netstat -tlnp | grep :22

   # Check firewall
   sudo ufw status
   sudo ufw allow ssh
   ```

### Q: "Cannot edit network configuration with netplan"

**Solution:**

1. **Check existing config:**

   ```bash
   ls /etc/netplan/
   # Use the actual filename you see
   ```

2. **Correct netplan format:**

   ```yaml
   network:
     version: 2
     ethernets:
       enp0s3: # Use your actual interface name
         addresses:
           - 192.168.100.20/24
   ```

3. **Apply and test:**
   ```bash
   sudo netplan try  # Test configuration
   sudo netplan apply  # Apply if test succeeds
   ```

---

## 🔒 Kali Linux Network Issues

### Q: "Kali Linux network interface names are different (enp0s3 instead of eth0)"

**Solution:**

1. **Find actual interface names:**

   ```bash
   ip link show
   # Note the interface names (usually enp0s3, enp0s8, etc.)
   ```

2. **Use actual names in configuration:**

   ```bash
   sudo nano /etc/network/interfaces
   ```

   Update with correct names:

   ```
   auto enp0s3
   iface enp0s3 inet dhcp

   auto enp0s8
   iface enp0s8 inet static
   address 192.168.100.10
   netmask 255.255.255.0
   ```

### Q: "Kali Linux won't get internet connection"

**Solution:**

1. **Check DNS configuration:**

   ```bash
   # Add DNS servers
   echo "nameserver 8.8.8.8" | sudo tee -a /etc/resolv.conf
   echo "nameserver 8.8.4.4" | sudo tee -a /etc/resolv.conf
   ```

2. **Restart network manager:**

   ```bash
   sudo systemctl restart NetworkManager
   ```

3. **Use NetworkManager for easier setup:**
   ```bash
   # Connect to internet interface via GUI
   nmtui
   ```

---

## 🛡️ Suricata Installation and Configuration

### Q: "Suricata won't install or shows dependency errors"

**Solution:**

1. **Update package lists:**

   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```

2. **Install from official repository:**

   ```bash
   # Add Suricata repository
   sudo add-apt-repository ppa:oisf/suricata-stable
   sudo apt update
   sudo apt install suricata -y
   ```

3. **If still failing:**
   ```bash
   # Install dependencies manually
   sudo apt install libpcre3-dev libyaml-0-2 libyaml-dev pkg-config zlib1g zlib1g-dev libcap-ng-dev libcap-ng0 make libmagic-dev libjansson-dev libjansson4 libhiredis-dev libhiredis0.14 libevent-2.1-6 libevent-dev python3-yaml rustc cargo -y
   ```

### Q: "Suricata configuration test fails"

**Common errors and solutions:**

1. **"Interface 'eth0' not found":**

   ```bash
   # Check actual interface name
   ip link show

   # Edit config with correct interface
   sudo nano /etc/suricata/suricata.yaml
   # Find 'interface:' and update to correct name (e.g., enp0s8)
   ```

2. **"HOME_NET configuration error":**

   ```yaml
   # In /etc/suricata/suricata.yaml, find and update:
   vars:
     address-groups:
       HOME_NET: "192.168.100.0/24"
       EXTERNAL_NET: "!$HOME_NET"
   ```

3. **"Rules file not found":**

   ```bash
   # Update rules database
   sudo suricata-update

   # Check rules location
   ls /var/lib/suricata/rules/
   ```

### Q: "What does this Suricata test output mean?"

**Understanding test output:**

- ✅ **"Configuration provided was successfully loaded"** = Good!
- ❌ **"ERROR: Configuration failed"** = Check yaml syntax
- ⚠️ **"WARNING: No rules loaded"** = Run `sudo suricata-update`
- ℹ️ **"INFO: Found X rules"** = Rules loaded successfully

**Sample good output:**

```
Notice: suricata: This is Suricata version X.X.X
Info: cpu: CPUs/cores online: X
Info: suricata: Configuration provided was successfully loaded. Exiting.
```

---

## 📊 Log Monitoring and Alerts

### Q: "Suricata fast.log is empty - is this normal?"

**A: Yes, this is normal if no attacks have been detected yet. Here's how to verify:**

1. **Check if Suricata is running:**

   ```bash
   sudo systemctl status suricata
   # Should show "active (running)"
   ```

2. **Verify log file permissions:**

   ```bash
   ls -la /var/log/suricata/
   # Should show fast.log and eve.json files
   ```

3. **Generate test traffic:**

   ```bash
   # Simple ping to generate ICMP traffic
   ping -c 5 192.168.100.20
   ```

4. **Check eve.json for any traffic:**
   ```bash
   sudo tail /var/log/suricata/eve.json
   ```

### Q: "How do I know if Suricata is actually monitoring?"

**Solution:**

1. **Check running status:**

   ```bash
   sudo systemctl status suricata
   sudo ps aux | grep suricata
   ```

2. **Monitor live traffic:**

   ```bash
   # In one terminal, start monitoring
   sudo tail -f /var/log/suricata/eve.json

   # In another terminal, generate traffic
   ping 192.168.100.20
   ```

3. **Verify interface monitoring:**
   ```bash
   # Check which interface Suricata is monitoring
   sudo netstat -i
   sudo tcpdump -i enp0s8 -c 5
   ```

### Q: "My monitoring script isn't working"

**Solution:**

1. **Make script executable:**

   ```bash
   chmod +x ~/monitor_alerts.sh
   ```

2. **Fix common script issues:**

   ```bash
   #!/bin/bash
   # Ensure proper shebang line

   # Check if log file exists
   if [ ! -f /var/log/suricata/fast.log ]; then
       echo "Error: Suricata log file not found"
       exit 1
   fi

   # Monitor with timestamp
   tail -f /var/log/suricata/fast.log | while read line; do
       echo "[$(date '+%Y-%m-%d %H:%M:%S')] $line"
   done
   ```

---

## 🎯 Attack Simulation Issues

### Q: "Hydra (brute force tool) is not installed"

**Solution:**

```bash
# Update and install
sudo apt update
sudo apt install hydra -y

# Alternative installation
sudo apt install hydra-gtk -y
```

### Q: "Nmap commands aren't working"

**Solution:**

```bash
# Install nmap
sudo apt install nmap -y

# Basic connectivity test first
ping -c 3 192.168.100.20

# Then try simple scan
nmap -p 22,80 192.168.100.20
```

### Q: "SSH brute force attack isn't generating alerts"

**Check these items:**

1. **Verify SSH is running on target:**

   ```bash
   # On Ubuntu VM
   sudo systemctl status ssh
   sudo netstat -tlnp | grep :22
   ```

2. **Check Suricata rule threshold:**

   ```bash
   # Rule might require more attempts
   # Edit custom.rules to lower threshold
   sudo nano /etc/suricata/rules/custom.rules

   # Change from count 5 to count 2 for testing:
   alert tcp any any -> $HOME_NET 22 (msg:"SSH Brute Force Test"; flow:to_server,established; content:"SSH"; threshold:type both, track by_src, count 2, seconds 60; sid:1001; rev:1;)
   ```

3. **Restart Suricata after rule changes:**
   ```bash
   sudo systemctl restart suricata
   ```

### Q: "Port scan isn't being detected"

**Solution:**

1. **Lower detection threshold:**

   ```bash
   # Edit detection rule
   sudo nano /etc/suricata/rules/custom.rules

   # Reduce count for testing
   alert tcp any any -> $HOME_NET any (msg:"Port Scan Test"; flags:S; threshold:type both, track by_src, count 5, seconds 60; sid:1003; rev:1;)
   ```

2. **Use more aggressive scan:**
   ```bash
   # More obvious port scan
   nmap -sS -p 1-100 --scan-delay 0.1s 192.168.100.20
   ```

---

## 🚀 Performance and Resource Problems

### Q: "VMs are running very slowly"

**Solution:**

1. **Increase VM resources:**

   - Kali: 6-8GB RAM, 2-4 CPU cores
   - Ubuntu: 4GB RAM, 2 CPU cores

2. **Enable hardware acceleration:**

   ```
   VM Settings → System → Acceleration
   ✓ Enable VT-x/AMD-V
   ✓ Enable Nested Paging
   ```

3. **Optimize host system:**
   - Close unnecessary programs
   - Disable Windows Defender real-time scanning for VM folder
   - Use SSD storage if available

### Q: "Suricata is consuming too much CPU/memory"

**Solution:**

1. **Reduce logging verbosity:**

   ```yaml
   # In /etc/suricata/suricata.yaml
   outputs:
     - fast:
         enabled: yes
         filename: fast.log
         append: yes
     - eve-log:
         enabled: yes
         filename: eve.json
         types:
           - alert
           # Remove other types for better performance
   ```

2. **Limit rule sets:**
   ```bash
   # Only load essential rules
   sudo suricata-update --disable-conf /etc/suricata/disable.conf
   ```

---

## 🔬 Advanced Troubleshooting

### Q: "How do I debug network connectivity issues step by step?"

**Systematic troubleshooting:**

1. **Layer 1 - Physical/Virtual:**

   ```bash
   # Check if interfaces exist
   ip link show
   ```

2. **Layer 2 - Data Link:**

   ```bash
   # Check interface status
   ip addr show
   # Should show UP state and IP addresses
   ```

3. **Layer 3 - Network:**

   ```bash
   # Test local connectivity
   ping 192.168.100.10  # From Ubuntu
   ping 192.168.100.20  # From Kali
   ```

4. **Layer 4 - Transport:**
   ```bash
   # Test specific services
   telnet 192.168.100.20 22  # SSH port
   nc -zv 192.168.100.20 22  # Port connectivity
   ```

### Q: "Wireshark shows no traffic"

**Solution:**

1. **Run Wireshark with proper privileges:**

   ```bash
   sudo wireshark
   ```

2. **Select correct interface:**

   - Use the internal network interface (enp0s8, etc.)
   - NOT the NAT interface

3. **Generate traffic while capturing:**
   ```bash
   # Keep Wireshark running and execute:
   ping -c 10 192.168.100.20
   nmap -p 22,80 192.168.100.20
   ```

### Q: "JSON logs are not formatted properly"

**Solution:**

```bash
# Format JSON output for readability
sudo cat /var/log/suricata/eve.json | jq '.'

# Filter for alerts only
sudo cat /var/log/suricata/eve.json | jq 'select(.event_type=="alert")'

# Install jq if needed
sudo apt install jq -y
```

---

## 🆘 Emergency Reset Procedures

### If Everything Breaks - Reset Steps:

1. **Reset Network Configuration:**

   ```bash
   # On Kali
   sudo systemctl restart networking
   sudo systemctl restart NetworkManager

   # On Ubuntu
   sudo netplan apply
   sudo systemctl restart systemd-networkd
   ```

2. **Reset Suricata Configuration:**

   ```bash
   # Backup and reset config
   sudo cp /etc/suricata/suricata.yaml /etc/suricata/suricata.yaml.backup
   sudo apt-get purge suricata -y
   sudo apt-get install suricata -y
   sudo suricata-update
   ```

3. **VM Network Reset:**
   - Shut down both VMs
   - VirtualBox → VM Settings → Network → Reset to defaults
   - Reconfigure Internal Network "SecurityLab"
   - Start VMs and reconfigure IPs

---

## 🔍 Diagnostic Commands Reference

**Quick diagnostic commands to run when things aren't working:**

```bash
# Network diagnostics
ip addr show                    # Show all interfaces and IPs
ip route show                   # Show routing table
ping 192.168.100.10            # Test connectivity
netstat -tlnp                  # Show listening ports
ss -tuln                       # Modern alternative to netstat

# Suricata diagnostics
sudo suricata -T -v            # Test configuration
sudo systemctl status suricata # Check service status
sudo journalctl -u suricata    # Check service logs
ls -la /var/log/suricata/      # Check log files

# System diagnostics
free -h                        # Check memory usage
df -h                          # Check disk space
top                            # Check running processes
sudo systemctl --failed       # Check failed services
```

---

## 📞 Getting Additional Help

**Before asking for help, please provide:**

1. **Exact error message** (copy/paste, don't paraphrase)
2. **Which VM** you're working on (Kali or Ubuntu)
3. **Which step** in the project you're on
4. **Output of diagnostic commands:**
   ```bash
   ip addr show
   sudo systemctl status suricata
   ```
5. **Screenshot** of the error if possible

**Common mistakes to avoid:**

- Not using `sudo` when required
- Mixing up VM IP addresses (10 vs 20)
- Using wrong interface names (eth0 vs enp0s3)
- Not restarting services after configuration changes
- Having VMs on different network types (NAT vs Internal)

---

**📝 Remember:** Most issues are network configuration problems. When in doubt, restart the VMs and double-check the network settings in VirtualBox first!

**🔄 Keep this troubleshooting guide bookmarked** - you'll likely need to refer back to it multiple times during the project.
