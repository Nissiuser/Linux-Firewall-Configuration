# Linux Firewall Configuration Report

This repository contains a detailed report on configuring a **Linux firewall** using `iptables` on a Kali Linux virtual machine.  
The configuration follows a **default deny policy** for incoming and forwarding traffic, while selectively allowing essential connections.

---

## 📄 Report
The full PDF report is available here:  
[**Linux_Firewall_Configuration_Report.pdf**](Linux_Firewall_Configuration_Report.pdf)  

It includes:
- Initial firewall status check  
- Applying new rules for security  
- Allowing localhost and established connections  
- Enabling SSH access from a specific IP  

---

## ⚙️ Commands Used
```bash
# View current firewall rules
sudo iptables -L -n

# Set default policies
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

# Allow localhost and established connections
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Allow SSH from a specific IP
sudo iptables -A INPUT -p tcp -s 192.168.1.42 --dport 22 -j ACCEPT
