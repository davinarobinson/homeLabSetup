# Home Lab – IT Systems Setup

## Overview
This project demonstrates a simulated IT environment using **VirtualBox** with both Windows and Linux virtual machines.  
The goal was to practice system administration, troubleshooting, and cybersecurity tasks commonly required in IT support and help desk roles.  

## Objectives
- Build and configure multiple virtual machines in VirtualBox.  
- Practice user account management, permissions, and shared resources.  
- Implement basic networking and cybersecurity controls.  
- Document troubleshooting steps and solutions.  

---

## Tools & Technologies
- **VirtualBox** (virtualization platform)  
- **Windows 10/11 VM** (end-user environment)  
- **Ubuntu Linux VM** (server/admin environment)  
- Networking (NAT / Host-Only)  
- Security tools: Windows Group Policy, Ubuntu firewall (UFW)  

---

## Setup Process

### 1. VirtualBox Installation
- Installed Oracle VirtualBox on host machine.  
- Downloaded ISOs:  
  - Windows 10 (Microsoft Evaluation Center)  
  - Ubuntu 22.04 LTS (ubuntu.com)  

### 2. Windows VM Configuration
- Created **Admin** and **Standard User** accounts.  
- Configured **Group Policy Objects (GPOs)**:  
  - Password length requirements  
  - Screen lock timeout  
- Set up **shared folder** between users with different permissions.  

### 3. Linux VM Configuration
- Installed Ubuntu and created multiple users.  
- Configured **SSH access** for remote login.  
- Set up **shared directory** with permissions using `chmod` and `chown`.  
- Enabled **firewall rules** with `ufw`.  

### 4. Networking
- Connected Windows and Linux VMs to the same VirtualBox network.  
- Verified connectivity with `ping`.  
- Assigned static IPs for consistency.  

### 5. Cybersecurity Enhancements
- Windows: enabled **BitLocker** encryption (if supported).  
- Linux: configured **fail2ban** to block repeated failed login attempts.  

---

## Troubleshooting Examples
- Fixed connectivity issue by adjusting VirtualBox network adapter settings.  
- Resolved Linux permission errors by correcting group ownership.  
- Restored disabled Windows service to restore application functionality.  

---

## Screenshots
(Add screenshots here — e.g., user accounts page, terminal with `ping`, firewall rules, shared folder properties.)  

---

## Lessons Learned
- Gained hands-on practice with **system administration tasks**.  
- Improved understanding of **networking basics** and troubleshooting.  
- Reinforced knowledge of **cybersecurity measures** in both Windows and Linux environments.  

---

## Next Steps
- Automate setup with **PowerShell** or **Bash** scripts.  
- Expand lab with **Active Directory** and multiple Windows clients.  
- Explore more advanced security tools (IDS/IPS, vulnerability scanning).  
