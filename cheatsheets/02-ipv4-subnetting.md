<p align="center">
  <img src="../assets/header.svg" alt="CCNA Cheat Sheets Header" width="100%">
</p>

<p align="center">
  <a href="../README.md">🏠 Back to Home</a> |
  <a href="../cheatsheets/README.md">📘 Cheat Sheets</a> |
  <a href="../labs/README.md">🧪 Labs</a> |
  <a href="../troubleshooting/README.md">🛠️ Troubleshooting</a>
</p>

---

# 02. IPv4 Addressing and Subnetting

<p align="center">
  <img src="../images/02-ipv4-subnetting.svg" alt="IPv4 Subnetting illustration" width="100%">
</p>


## 🎯 Purpose

CIDR, VLSM, private IP, public IP, gateway and subnet masks.

## 🧠 Key Concepts

- Definition and purpose
- When to use it in real networks
- Common design mistakes
- Useful verification commands
- Troubleshooting checklist

## 🧾 Cheat Sheet Summary

| Item | Notes |
|---|---|
| Topic | IPv4 Addressing and Subnetting |
| CCNA Area | Networking Fundamentals / IP Connectivity / Security / Automation |
| Skill Level | Beginner to Intermediate |
| Best Tool | Cisco Packet Tracer, Cisco IOS, lab switch/router |

## ⚙️ Configuration Template


```bash
# Enter privileged EXEC mode
enable

# Enter global configuration mode
configure terminal

# Set hostname
hostname R1

# Disable DNS lookup for mistyped commands
no ip domain-lookup

# Save configuration
end
write memory
```


## 🔎 Verification Commands

```bash
show running-config
show startup-config
show ip interface brief
show interfaces status
show ip route
show logging
```

## 🛠️ Troubleshooting Checklist

- Check physical connectivity first.
- Confirm IP addressing, subnet mask and default gateway.
- Verify VLAN and trunk configuration where relevant.
- Review routing table and ACL impact.
- Save configuration after successful testing.

## 🧪 Mini Lab Idea

Create a small topology with two PCs, one switch and one router. Configure the related feature, test connectivity, then intentionally break one setting and troubleshoot it.


---

## 👨‍💻 Author

**Xuan Toan Nguyen**  
IT Support | Systems Administration Student | Networking | Windows | Microsoft 365 | Cloud Computing  
📍 Adelaide, South Australia, Australia  
🥈 Silver Medalist – WorldSkills Australia South Australian Regional Competition 2026 (Cloud Computing)  

🔗 **LinkedIn:** [toan-nguyen-it-oz](https://www.linkedin.com/in/toan-nguyen-it-oz)  
🔗 **GitHub:** [toannguyenitoz](https://github.com/toannguyenitoz)  

**#ToanNguyenITOz**

<p align="center">Keep Learning • Keep Building • Keep Troubleshooting</p>
