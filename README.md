# 🔐 CyberSecurity Task 1 – Network Port Scan

This task involves performing a network port scan using Nmap to identify live hosts, open ports, and running services in the subnet **192.168.5.32/24**.

---

## 📌 **Objective**
- Discover active devices in the local subnet  
- Identify open ports  
- Detect running services and versions  
- Save scan results in a text file  
- Provide screenshots as proof of execution

---

## 🛠 **Tools Used**
- **Nmap 7.80**  
- **Ubuntu Linux Terminal**

---

## 📡 **Nmap Command Used**

```bash
sudo nmap -sS -sV -T4 -oN scan-results.txt 192.168.5.32/24
