# 🛡️ Task 14 – Linux Server Hardening & Secure Configuration

## 📌 Objective
The objective of this task is to harden a Linux server by applying secure configuration practices to protect it from common security threats and reduce the overall attack surface.

---

## 🖥️ Environment Used
- **Operating System:** Ubuntu / Kali Linux
- **User Access:** Non-root sudo user
- **Tools Used:**  
  - UFW (Firewall)  
  - OpenSSH  
  - systemctl  
  - APT package manager  
  - Lynis (optional security audit)

---

## 🔍 Task Description
Linux server hardening involves configuring system settings securely by:
- Managing users and permissions
- Securing remote access
- Restricting network traffic
- Disabling unnecessary services
- Protecting sensitive system files
- Monitoring system and authentication logs

---

## 🧩 Steps Performed

### 1️⃣ System Review
- Listed users and groups
- Checked running services
- Identified open network ports

Commands:
```bash
cut -d: -f1 /etc/passwd
systemctl list-units --type=service --state=running
ss -tuln
