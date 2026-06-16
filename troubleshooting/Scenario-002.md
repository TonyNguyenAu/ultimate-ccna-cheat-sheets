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

# Scenario 002 – PC can ping gateway but not internet

## Symptoms

- User reports connectivity or performance issue.
- Ping, DNS, application access or routing may be affected.

## Possible Causes

- Incorrect IP address, subnet mask or gateway.
- VLAN, trunk, routing or ACL misconfiguration.
- Interface shutdown, cable issue or security feature blocking traffic.

## Step-by-Step Troubleshooting

```bash
# Check interface state
show ip interface brief

# Check configuration
show running-config

# Check switching information
show vlan brief
show interfaces trunk
show mac address-table

# Check routing
show ip route
ping <destination-ip>
traceroute <destination-ip>
```

## Fix Template

```bash
enable
configure terminal
! Apply the required correction based on the root cause
end
write memory
```

## Documentation Note

Record the issue, root cause, fix, test result and final configuration change.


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
