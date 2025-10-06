# Cybersecurity Project: Building Your First Network Intrusion Detection System (IDS)

## Project Objective

In this hands-on project, you'll learn to set up and configure a basic Network Intrusion Detection System (IDS) using open-source tools. You'll simulate network attacks, analyze traffic patterns, and create custom detection rules. By the end of this project, you'll understand how network monitoring works and how cybersecurity professionals detect and respond to threats in real-time.

**Learning Goals:**

- Understand the fundamentals of network intrusion detection
- Learn to analyze network traffic and identify suspicious patterns
- Gain hands-on experience with industry-standard security tools
- Develop skills in creating and customizing security rules
- Practice incident documentation and response procedures

---

## Prerequisites and Required Tools

### Technical Requirements

- **Computer with at least 8GB RAM** (16GB recommended)
- **50GB free disk space**
- **Stable internet connection**
- **Administrative privileges** on your computer

### Software to Install

1. **VirtualBox** (Free) - For creating virtual machines
   - Download from: https://www.virtualbox.org/
2. **Kali Linux VM** - Security-focused Linux distribution
   - Download from: https://www.kali.org/get-kali/#kali-virtual-machines
3. **Ubuntu Server VM** - For target/victim machine
   - Download from: https://ubuntu.com/download/server
4. **Wireshark** - Network protocol analyzer
   - Download from: https://www.wireshark.org/

### Knowledge Prerequisites

- Basic understanding of networking concepts (IP addresses, ports, protocols)
- Familiarity with command-line interfaces (helpful but not required)
- Basic understanding of virtualization concepts

---

## Project Setup Instructions

### Phase 1: Environment Setup (30-45 minutes)

#### Step 1: Install VirtualBox

1. Download VirtualBox from the official website
2. Run the installer with administrative privileges
3. Accept all default settings during installation
4. Restart your computer if prompted

![VirtualBox main window after successful installation](/images/ss1.png)

#### Step 2: Set Up Kali Linux VM (Security Analysis Machine)

1. Open VirtualBox and click "New" to create a new virtual machine
2. Configure the VM settings:

   - **Name:** Kali-SecurityLab
   - **Type:** Linux
   - **Version:** Debian (64-bit)
   - **Memory:** 4096 MB (4GB)
   - **Hard disk:** Create a virtual hard disk (50GB, dynamically allocated)

3. Import the pre-built Kali Linux VM image:

   - Download the VirtualBox image from Kali.org
   - In VirtualBox, go to File → Import Appliance
   - Select the downloaded .ova file
   - Adjust settings if needed (ensure at least 4GB RAM)

4. Configure network settings:
   - Select your Kali VM and click "Settings"
   - Go to "Network" → "Adapter 1"
   - Set "Attached to" → "Internal Network"
   - Name: "SecurityLab"

> ⚠️ **Having VM setup issues?** See [VM Setup and Installation Issues](TROUBLESHOOTING.md#vm-setup-and-installation-issues) in the troubleshooting guide.

![Kali Linux desktop after successful login](/images/ss2.png)

#### Step 3: Set Up Ubuntu Server VM (Target Machine)

1. Create a new VM in VirtualBox:

   - **Name:** Ubuntu-Target
   - **Type:** Linux
   - **Version:** Ubuntu (64-bit)
   - **Memory:** 2048 MB (2GB)
   - **Hard disk:** 25GB, dynamically allocated

2. Install Ubuntu Server:

   - Mount the Ubuntu Server ISO to your VM
   - Start the VM and follow the installation wizard
   - Create a user account (remember the credentials!)
   - Install OpenSSH server when prompted

3. Configure network settings:
   - Set "Attached to" → "Internal Network"
   - Name: "SecurityLab" (same as Kali)

> 💡 **Ubuntu Server showing terminal?** This is normal! See [Ubuntu Server Configuration](TROUBLESHOOTING.md#ubuntu-server-configuration) for what to type first.

![Both VMs running simultaneously in VirtualBox](/images/ss3.png)

---

### Phase 2: Network Configuration and Tool Setup (45-60 minutes)

#### Step 4: Configure Network Connectivity

1. **On Kali Linux:**

   ```bash
   # Check network interface
   ip addr show

   # Configure static IP
   sudo nano /etc/network/interfaces
   ```

   Add these lines:

   ```
   auto eth0
   iface eth0 inet static
   address 192.168.100.10
   netmask 255.255.255.0
   ```

2. **On Ubuntu Server:**

   ```bash
   # Configure static IP
   sudo nano /etc/netplan/00-installer-config.yaml
   ```

   Configure as:

   ```yaml
   network:
     version: 2
     ethernets:
       enp0s3:
         addresses:
           - 192.168.100.20/24
   ```

   Apply configuration:

   ```bash
   sudo netplan apply
   ```

3. **Test connectivity:**
   From Kali: `ping 192.168.100.20`
   From Ubuntu: `ping 192.168.100.10`

> 🚨 **VMs can't ping each other?** This is the most common issue! See [Network Configuration Problems](TROUBLESHOOTING.md#network-configuration-problems) for step-by-step solutions.

![Showing successful ping results between both machines](/images/ss4.png)

#### Step 5: Install and Configure Suricata IDS on Kali

1. **Install Suricata:**

   ```bash
   sudo apt update
   sudo apt install suricata
   ```

2. **Configure Suricata:**

   ```bash
   # Edit main configuration file
   sudo nano /etc/suricata/suricata.yaml
   ```

   Key configurations to modify:

   - Set `HOME_NET` to "192.168.100.0/24"
   - Set `EXTERNAL_NET` to "!$HOME_NET"
   - Configure interface to monitor: "eth0"

3. **Download and update rule sets:**

   ```bash
   sudo suricata-update
   ```

4. **Test Suricata configuration:**
   ```bash
   sudo suricata -T -c /etc/suricata/suricata.yaml -v
   ```

> 🔧 **Suricata won't start or configuration fails?** See [Suricata Installation and Configuration](TROUBLESHOOTING.md#suricata-installation-and-configuration) for detailed solutions and error explanations.

![successful Suricata configuration test results](/images/ss5.png)

---

### Phase 3: Creating Detection Rules and Monitoring (60-75 minutes)

#### Step 6: Create Custom Detection Rules

1. **Create a custom rules file:**

   ```bash
   sudo nano /etc/suricata/rules/custom.rules
   ```

2. **Add basic detection rules:**

   ```
   # Detect SSH brute force attempts
   alert tcp any any -> $HOME_NET 22 (msg:"Possible SSH Brute Force"; flow:to_server,established; content:"SSH"; threshold:type both, track by_src, count 5, seconds 60; sid:1001; rev:1;)

   # Detect ICMP ping sweeps
   alert icmp any any -> $HOME_NET any (msg:"ICMP Ping Sweep Detected"; itype:8; threshold:type both, track by_src, count 10, seconds 10; sid:1002; rev:1;)

   # Detect suspicious port scans
   alert tcp any any -> $HOME_NET any (msg:"Port Scan Detected"; flags:S; threshold:type both, track by_src, count 20, seconds 60; sid:1003; rev:1;)

   # Detect HTTP traffic to suspicious domains
   alert http any any -> any any (msg:"Suspicious Domain Access"; content:"malicious"; http_host; sid:1004; rev:1;)
   ```

3. **Include custom rules in main configuration:**

   ```bash
   sudo nano /etc/suricata/suricata.yaml
   ```

   Add under rule-files section:

   ```yaml
   rule-files:
     - custom.rules
   ```

![custom rules file with the detection rules](/images/ss6.png)

#### Step 7: Start Monitoring and Log Analysis

1. **Start Suricata in monitoring mode:**

   ```bash
   sudo suricata -c /etc/suricata/suricata.yaml -i eth0 -v
   ```

2. **In a new terminal, monitor alerts in real-time:**

   ```bash
   sudo tail -f /var/log/suricata/fast.log
   ```

3. **Set up log rotation and management:**

   ```bash
   # Create a monitoring script
   nano ~/monitor_alerts.sh
   ```

   Add:

   ```bash
   #!/bin/bash
   echo "Starting IDS Monitoring Dashboard"
   echo "=================================="
   echo "Press Ctrl+C to stop monitoring"
   echo ""

   tail -f /var/log/suricata/fast.log | while read line; do
       echo "[$(date)] $line"
   done
   ```

   Make executable:

   ```bash
   chmod +x ~/monitor_alerts.sh
   ```

![Suricata running and monitoring the network interface](/images/ss7.png)

---

### Phase 4: Simulating Attacks and Testing Detection (45-60 minutes)

#### Step 8: Generate Test Traffic and Attacks

1. **From Kali Linux, simulate various attacks against Ubuntu:**

   **SSH Brute Force Simulation:**

   ```bash
   # Install hydra for brute force testing
   sudo apt install hydra

   # Create a small wordlist
   echo -e "admin\nroot\nubuntu\ntest\npassword" > /tmp/users.txt
   echo -e "password\n123456\nadmin\nroot\nubuntu" > /tmp/passwords.txt

   # Run brute force attack (this should trigger our SSH rule)
   hydra -L /tmp/users.txt -P /tmp/passwords.txt ssh://192.168.100.20
   ```

   **Port Scan Simulation:**

   ```bash
   # Install nmap if not available
   sudo apt install nmap

   # Perform port scan (should trigger port scan detection)
   nmap -sS -p 1-1000 192.168.100.20
   ```

   **Ping Sweep Simulation:**

   ```bash
   # Rapid ping to trigger ICMP detection
   for i in {1..15}; do ping -c 1 192.168.100.20; done
   ```

2. **Monitor alerts in real-time:**
   - Keep your monitoring terminal open
   - Watch for alerts as attacks are executed
   - Note the different alert types and severity levels

![Alert monitoring terminal showing detected SSH Brute Force attack](/images/ss8.png)

#### Step 9: Analyze Traffic with Wireshark

1. **Install Wireshark on Kali:**

   ```bash
   sudo apt install wireshark
   ```

2. **Capture network traffic:**

   ```bash
   # Start Wireshark with GUI
   sudo wireshark
   ```

   - Select interface "eth0"
   - Start capturing
   - Run one of your attack simulations again
   - Stop capture after 2-3 minutes

3. **Analyze captured packets:**
   - Filter for SSH traffic: `tcp.port == 22`
   - Filter for ICMP traffic: `icmp`
   - Look for patterns that match your IDS alerts
   - Examine packet details and timing

![Wireshark captured SSH Brute Force attack traffic with applied tcp filter](/images/ss9.png)

---

### Phase 5: Incident Response and Documentation (30-45 minutes)

#### Step 10: Create an Incident Response Log

1. **Create incident documentation template:**

   ```bash
   nano ~/incident_log.txt
   ```

   Template:

   ```
   NETWORK SECURITY INCIDENT LOG
   =============================

   Date: [Current Date]
   Analyst: [Your Name]
   Lab Environment: Kali Linux IDS → Ubuntu Target

   INCIDENT #1: SSH BRUTE FORCE ATTACK
   -----------------------------------
   Time Detected: [Timestamp]
   Source IP: 192.168.100.10
   Target IP: 192.168.100.20
   Attack Type: SSH Brute Force
   Rule Triggered: SID 1001
   Severity: High

   Description:
   Detected multiple failed SSH login attempts from Kali machine targeting Ubuntu server.
   Attack attempted common username/password combinations.

   Evidence:
   - Suricata Alert: [Copy alert message]
   - Wireshark Analysis: [Note packet patterns]
   - Log Entries: [Relevant log snippets]

   Response Actions:
   1. Confirmed attack through log analysis
   2. Verified rule effectiveness
   3. Documented attack patterns
   4. Recommended: Implement account lockout policies

   ==========================================

   INCIDENT #2: PORT SCAN ACTIVITY
   -------------------------------
   [Continue similar format for other detected attacks]
   ```

2. **Analyze log files for additional insights:**

   ```bash
   # Check detailed Suricata logs
   sudo cat /var/log/suricata/eve.json | grep -i "alert" | tail -10

   # Check system logs for SSH attempts
   sudo grep "ssh" /var/log/auth.log | tail -10
   ```

#### Step 11: Create Detection Rule Improvements

1. **Based on your testing, refine detection rules:**

   ```bash
   sudo nano /etc/suricata/rules/custom.rules
   ```

   Enhanced rules:

   ```
   # More specific SSH brute force detection
   alert tcp any any -> $HOME_NET 22 (msg:"SSH Brute Force - Multiple Failed Attempts"; flow:to_server,established; content:"SSH-2.0"; threshold:type both, track by_src, count 3, seconds 30; reference:url,security-lab.local; sid:1001; rev:2;)

   # Enhanced port scan detection with specific flags
   alert tcp any any -> $HOME_NET ![22,80,443] (msg:"Suspicious Port Scan - Non-Standard Ports"; flags:S,!A; threshold:type both, track by_src, count 10, seconds 30; sid:1003; rev:2;)

   # HTTP User-Agent based detection
   alert http any any -> any any (msg:"Suspicious User-Agent Detected"; content:"sqlmap"; http_user_agent; sid:1005; rev:1;)
   ```

2. **Test improved rules:**
   ```bash
   sudo suricata -T -c /etc/suricata/suricata.yaml -v
   sudo systemctl restart suricata
   ```

---

## ⚠️ Need Help? Check the Troubleshooting Guide!

**🔧 Experiencing issues?** Most common problems are covered in our comprehensive **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** guide, including:

- VM setup and network configuration problems
- Ubuntu Server terminal navigation
- SSH service installation issues
- Kali Linux network interface problems
- Suricata installation and configuration errors
- Empty log files and monitoring issues
- Performance optimization tips
- Step-by-step diagnostic procedures

**📋 Quick troubleshooting checklist:**

- [ ] Both VMs on same "Internal Network" in VirtualBox
- [ ] Correct IP addresses configured (192.168.100.10/20)
- [ ] Services restarted after configuration changes
- [ ] Commands run with `sudo` when required

**For detailed solutions to 25+ common issues, see: [TROUBLESHOOTING.md](TROUBLESHOOTING.md)**

---

## Basic Troubleshooting Quick Reference

### Network Connectivity Problems

- **Issue:** VMs cannot ping each other
- **Solution:** Verify both VMs are on the same "Internal Network" and have correct IP addresses
- **Check:** `ip addr show` on both machines
- **Full solution:** See [Network Configuration Problems](TROUBLESHOOTING.md#network-configuration-problems) in troubleshooting guide

### Suricata Not Starting

- **Issue:** Configuration errors preventing startup
- **Solution:** Run `sudo suricata -T -c /etc/suricata/suricata.yaml -v` to check config
- **Common fixes:** Check YAML syntax, verify interface names, ensure proper permissions
- **Full solution:** See [Suricata Installation and Configuration](TROUBLESHOOTING.md#suricata-installation-and-configuration) in troubleshooting guide

### No Alerts Generated

- **Issue:** Attacks not triggering alerts
- **Solution:** Verify rules syntax, check threshold values, ensure traffic is flowing through monitored interface
- **Debug:** Use `sudo tcpdump -i eth0` to verify traffic capture
- **Full solution:** See [Log Monitoring and Alerts](TROUBLESHOOTING.md#log-monitoring-and-alerts) in troubleshooting guide

### Performance Issues

- **Issue:** VM running slowly
- **Solution:** Allocate more RAM to VMs, close unnecessary applications on host machine
- **Optimization:** Reduce Suricata logging verbosity if needed
- **Full solution:** See [Performance and Resource Problems](TROUBLESHOOTING.md#performance-and-resource-problems) in troubleshooting guide

---

## Extended Learning Opportunities

### Advanced Challenges

1. **Multi-Vector Attack Simulation:**

   - Combine multiple attack types in sequence
   - Create correlation rules to detect attack patterns
   - Implement automated response mechanisms

2. **Custom Signature Development:**

   - Research real malware signatures
   - Create detection rules for specific threats
   - Test against known attack samples (safely)

3. **Integration Projects:**

   - Connect IDS to SIEM system (ELK Stack)
   - Implement email alerting for critical events
   - Create a web-based monitoring dashboard

4. **Red Team vs. Blue Team Exercise:**
   - Set up additional VMs for complex scenarios
   - Practice attack techniques and defense strategies
   - Document complete incident response procedures

### Additional Tools to Explore

- **Snort:** Alternative IDS system
- **OSSEC:** Host-based intrusion detection
- **Security Onion:** Comprehensive security monitoring platform
- **pfSense:** Network firewall and security appliance

---

## Project Deliverables Checklist

Before completing this project, ensure you have:

- [ ] Successfully set up virtual lab environment
- [ ] Configured network connectivity between VMs
- [ ] Installed and configured Suricata IDS
- [ ] Created custom detection rules
- [ ] Generated test attacks and verified detection
- [ ] Analyzed network traffic with Wireshark
- [ ] Documented security incidents
- [ ] Created incident response procedures
- [ ] Taken all required screenshots
- [ ] Completed troubleshooting exercises

---

## Skills Learned and Concepts Reinforced

### Technical Skills Developed

#### Network Security Fundamentals

- **Traffic Analysis:** You've learned to examine network packets and identify suspicious patterns that indicate potential security threats
- **Protocol Understanding:** Gained deeper knowledge of TCP/IP, SSH, HTTP, and ICMP protocols and how they can be exploited
- **Network Segmentation:** Understood how to create isolated network environments for security testing and monitoring

#### Intrusion Detection Systems (IDS)

- **Signature-Based Detection:** Created custom rules to identify known attack patterns and suspicious behaviors
- **Log Analysis:** Developed skills in reading, interpreting, and correlating security logs from multiple sources
- **Alert Management:** Learned to tune detection systems to minimize false positives while maintaining security coverage
- **Real-Time Monitoring:** Gained experience with continuous network surveillance and threat detection

#### Virtualization and Lab Setup

- **Virtual Machine Management:** Mastered creating, configuring, and managing multiple VMs for security testing
- **Network Configuration:** Learned to set up isolated virtual networks for safe security experimentation
- **Environment Isolation:** Understood the importance of contained environments for security research and testing

#### Security Tools Proficiency

- **Suricata IDS:** Gained hands-on experience with enterprise-grade intrusion detection software
- **Wireshark:** Developed packet analysis skills essential for network troubleshooting and forensics
- **Command Line Operations:** Strengthened Linux/Unix command line skills crucial for cybersecurity work
- **Attack Simulation Tools:** Learned to use ethical hacking tools like Nmap and Hydra for security testing

### Cybersecurity Concepts Reinforced

#### Threat Detection and Analysis

- **Attack Patterns Recognition:** Developed ability to identify common attack signatures like brute force attempts and port scans
- **Behavioral Analysis:** Learned to establish network baselines and detect anomalous activities
- **Threat Intelligence:** Understood how to translate threat knowledge into actionable detection rules

#### Incident Response Methodology

- **Documentation Standards:** Practiced creating clear, detailed incident reports following industry standards
- **Evidence Collection:** Learned proper procedures for gathering and preserving digital evidence
- **Timeline Analysis:** Developed skills in reconstructing attack sequences from log data
- **Response Planning:** Created structured approaches to handling security incidents

#### Risk Assessment and Management

- **Vulnerability Identification:** Learned to identify potential security weaknesses in network configurations
- **Impact Analysis:** Developed skills in assessing the potential damage from different types of attacks
- **Mitigation Strategies:** Understood how to implement countermeasures to reduce security risks

#### Compliance and Best Practices

- **Security Monitoring:** Learned industry-standard practices for continuous security monitoring
- **Log Management:** Understood requirements for security log retention and analysis
- **Documentation Requirements:** Practiced creating documentation that meets compliance standards

### Career-Relevant Applications

#### SOC (Security Operations Center) Analyst Preparation

This project directly prepares you for SOC analyst roles by providing experience with:

- 24/7 security monitoring concepts
- Alert triage and investigation procedures
- Tool proficiency required in most SOC environments
- Incident escalation and documentation processes

#### Penetration Testing Foundation

The project builds penetration testing skills through:

- Network reconnaissance techniques
- Attack simulation and validation
- Understanding defensive perspectives
- Tool usage common in security assessments

#### Cybersecurity Engineering Skills

You've developed engineering skills including:

- Security architecture design and implementation
- Tool configuration and customization
- Performance tuning and optimization
- Integration of multiple security technologies

#### Forensics and Investigation Capabilities

The project enhanced investigation skills through:

- Digital evidence collection and analysis
- Timeline reconstruction from multiple data sources
- Pattern recognition in large datasets
- Report writing for technical and non-technical audiences

### Problem-Solving and Critical Thinking Development

#### Analytical Thinking

- **Pattern Recognition:** Developed ability to identify recurring themes in security data
- **Root Cause Analysis:** Learned to trace security incidents back to their origins
- **System Thinking:** Understood how different network components interact and affect security

#### Technical Problem-Solving

- **Troubleshooting Methodology:** Developed systematic approaches to diagnosing technical issues
- **Configuration Management:** Learned to manage complex system configurations and dependencies
- **Performance Optimization:** Gained experience in tuning systems for optimal security and performance

#### Communication Skills

- **Technical Writing:** Improved ability to document complex technical procedures clearly
- **Stakeholder Communication:** Learned to present security findings to different audiences
- **Knowledge Transfer:** Developed skills in teaching and explaining technical concepts

### Industry Readiness

Upon completing this project, you have demonstrated proficiency in:

1. **Core cybersecurity technologies** used in enterprise environments
2. **Hands-on security analysis** skills valued by employers
3. **Documentation and communication** abilities essential for security roles
4. **Problem-solving approaches** applicable to real-world security challenges
5. **Continuous learning mindset** crucial for staying current in cybersecurity

This project serves as a strong foundation for pursuing advanced cybersecurity certifications (Security+, CySA+, CEH) and provides practical experience that directly translates to entry-level cybersecurity positions in SOCs, security consulting, and IT security teams.

The combination of technical skills, security knowledge, and practical experience gained through this project demonstrates your readiness to contribute effectively to cybersecurity teams and continue growing in this dynamic field.

---

**Congratulations on completing your Network Intrusion Detection System project!** You've built a solid foundation in network security monitoring and developed practical skills that are directly applicable to cybersecurity careers. Keep practicing and exploring new security technologies to continue your growth in this exciting field.

---

_Project developed for Technical Cybersecurity Curriculum Developer Internship - October 2025_  
_Estimated completion time: 4-6 hours_  
_Difficulty level: Beginner to Intermediate_
