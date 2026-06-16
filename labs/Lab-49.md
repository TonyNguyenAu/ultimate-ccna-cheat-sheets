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

# Lab 49 – IOS password recovery concept

## Scenario

You are supporting a small business network. Implement **IOS password recovery concept** in Cisco Packet Tracer and verify the result.

## Topology

- 1 router
- 1 or 2 switches
- 2 to 4 PCs
- Optional server depending on the lab

## Build Steps in Packet Tracer

1. Place devices on the workspace.
2. Connect devices using correct cable types.
3. Assign IP addressing based on the table below.
4. Configure Cisco IOS commands.
5. Test using ping, traceroute and show commands.

## Sample Commands

```bash
# Start configuration
enable
configure terminal
hostname DEVICE-49
no ip domain-lookup

# Interface example
interface gigabitEthernet0/0
 description Connection for Lab 49 - IOS password recovery concept
 no shutdown

# Save configuration
end
write memory
```

## Verification

```bash
show ip interface brief
show running-config
show interfaces description
show ip route
ping 192.168.1.1
traceroute 8.8.8.8
```

## Expected Result

The configured network feature works correctly and the devices can communicate according to the design.

## Troubleshooting Tips

- Check cable status and interface shutdown state.
- Check VLAN membership and trunking.
- Check IP addressing and routing.
- Check ACL or security rules blocking traffic.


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
