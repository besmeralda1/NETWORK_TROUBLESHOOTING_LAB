# 🔍 Network Traffic Analysis with Wireshark & Azure NSGs

A hands-on networking lab using **Wireshark** to capture and analyze live network traffic between Azure Virtual Machines. This project covers real-world protocols including ICMP, SSH, DHCP, DNS, and RDP, while also demonstrating how **Azure Network Security Groups (NSGs)** control inbound and outbound traffic.

---

## 🛠️ Technologies Used

- Microsoft Azure (Virtual Machines, Network Security Groups)
- Windows 11 VM
- Ubuntu Linux VM
- Wireshark
- PowerShell
- RDP (Remote Desktop Protocol)

---

## 📋 Lab Overview

### 1. Environment Setup
- Created an Azure **Resource Group** containing two VMs:
  - A **Windows 11 VM** (used as the primary workstation)
  - An **Ubuntu Linux VM** (used as the target machine)
- Configured both VMs within the same **Virtual Network** to allow communication between them
<img width="1254" height="410" alt="image" src="https://github.com/user-attachments/assets/31b16042-ab82-4500-8435-d219cfa7e295" />

### 2. Wireshark Installation & General Traffic Inspection
- Used **RDP (port 3389)** to remote into the Windows VM
- Installed Wireshark and began capturing all live network traffic to and from the VM
<img width="1260" height="534" alt="image" src="https://github.com/user-attachments/assets/31d054d5-01a5-4551-9372-0918dd818e12" />

### 3. ICMP Traffic Filtering (Ping)
- Applied a Wireshark filter for **ICMP traffic only**
- Used PowerShell to ping the Linux VM's private IP address and observed the ICMP packets in Wireshark in real time
<img width="1280" height="606" alt="image" src="https://github.com/user-attachments/assets/e92fd557-67cd-47c8-994e-da352a7cfaec" />

### 4. Continuous Ping & Firewall Testing
- Initiated an **infinite ping** from the Windows VM to the Linux VM using:
  ```
  ping <Linux VM Private IP> -t
  ```
<img width="1260" height="704" alt="image" src="https://github.com/user-attachments/assets/1649808b-a52b-4c49-b8ee-fb213595e86b" />
- While the pings were running, navigated to the Linux VM's **NSG (Network Security Group)** in Azure
- Added an **inbound security rule** to block all ICMP traffic from the Windows VM
<img width="1268" height="558" alt="image" src="https://github.com/user-attachments/assets/4ba78511-7aff-433c-9dc3-02c60bbe252a" />

- Observed in Wireshark as the ICMP traffic was immediately blocked by the Azure firewall
<img width="1270" height="546" alt="image" src="https://github.com/user-attachments/assets/a84041e0-493b-4c50-a04d-6256e4ffd22d" />

- Deleted the rule afterward to restore connectivity and confirm pings resumed
<img width="1270" height="468" alt="image" src="https://github.com/user-attachments/assets/a3c2949d-3855-4742-b2e3-cf60e8c577c0" />


### 5. SSH Traffic Analysis
- Applied a Wireshark filter for **SSH traffic only**
<img width="1254" height="682" alt="image" src="https://github.com/user-attachments/assets/49f81434-1e0c-4854-b945-464fa1835e6c" />
- Used PowerShell to SSH into the Linux VM from the Windows VM
<img width="1274" height="684" alt="image" src="https://github.com/user-attachments/assets/2cd7cdd5-cf94-41ca-a79d-3acad7ae3cf0" />
- Ran various Linux commands from within the SSH session and observed the encrypted SSH packets being captured in Wireshark
- Terminated the SSH connection when finished

### 6. DHCP Traffic Analysis
- Applied a Wireshark filter for **DHCP traffic only**
- Used PowerShell to request an IP address renewal, generating DHCP traffic
<img width="1300" height="572" alt="image" src="https://github.com/user-attachments/assets/20c05a98-6855-4d60-b4e8-f265145a282d" />

- Confirmed the DHCP server was actively responding in the Wireshark capture

### 7. DNS Traffic Analysis
- Applied a Wireshark filter for **DNS traffic only**
- Used `nslookup google.com` in PowerShell to trigger a DNS lookup
<img width="1276" height="580" alt="image" src="https://github.com/user-attachments/assets/1b06a674-28a7-48b4-a889-d2d6efa7f9a9" />

- Observed the DNS query and response packets in Wireshark, confirming DNS was functioning correctly

### 8. RDP Traffic Analysis
- Applied a Wireshark filter for **RDP traffic only**
<img width="1280" height="754" alt="image" src="https://github.com/user-attachments/assets/9244f50b-5adb-4e10-8402-4ebbb6f52a7d" />

- Observed the constant stream of RDP packets being generated — demonstrating that RDP functions as a live stream, producing continuous traffic as long as the session is active

---

## 💡 Key Takeaways

- Gained hands-on experience capturing and analyzing real network traffic using Wireshark
- Demonstrated how Azure NSGs function as a cloud-based firewall to control traffic at the network level
- Developed a practical understanding of core networking protocols: **ICMP, SSH, DHCP, DNS, and RDP**
- Practiced cross-platform administration by controlling a Linux VM from a Windows host via SSH
- Reinforced the relationship between network security rules and observable traffic behavior
