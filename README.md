# Site-to-Site VPN Enterprise Network

## Project Objective
Designed and implemented a Site-to-Site GRE VPN tunnel between HQ and Branch offices using Cisco Packet Tracer to simulate secure enterprise WAN communication over an untrusted network.

---

## Technologies Used
- GRE Tunnel
- Site-to-Site VPN
- Static Routing
- WAN Connectivity
- Enterprise Branch Networking
- Cisco Packet Tracer

---

## Network Topology

![Topology](topology.png)

---

## Enterprise Architecture

| Device | Role |
|---|---|
| R1-HQ | Headquarters Router |
| R2-BRANCH | Branch Router |
| SW1-HQ | HQ LAN Switch |
| SW2-BRANCH | Branch LAN Switch |

---

## IP Addressing Scheme

### HQ LAN
| Device | IP Address |
|---|---|
| R1 G0/0 | 192.168.1.1 |
| HQ-PC | 192.168.1.10 |

---

### Branch LAN
| Device | IP Address |
|---|---|
| R2 G0/0 | 192.168.2.1 |
| BRANCH-PC | 192.168.2.10 |

---

### WAN Network
| Interface | IP Address |
|---|---|
| R1 S0/0/0 | 10.0.0.1 |
| R2 S0/0/0 | 10.0.0.2 |

---

### GRE Tunnel Network
| Tunnel Interface | IP Address |
|---|---|
| R1 Tunnel0 | 172.16.1.1 |
| R2 Tunnel0 | 172.16.1.2 |

---

## Features Implemented
- GRE Tunnel creation
- Site-to-Site VPN simulation
- Static routing over tunnel
- WAN serial connectivity
- Secure branch communication
- End-to-end connectivity verification

---

## Tunnel Configuration
- GRE tunnel established between HQ and Branch routers
- Tunnel source configured using WAN IP addresses
- Tunnel destination configured across WAN link
- Static routes configured through tunnel interfaces

---

## Verification Commands Used

```bash
show ip interface brief
show interface tunnel0
show ip route
show running-config
```

---

## Connectivity Testing
Successfully verified communication between HQ and Branch LAN networks through GRE tunnel infrastructure.

---

## Skills Demonstrated
- Enterprise WAN configuration
- GRE tunnel implementation
- VPN concepts
- Static routing
- WAN troubleshooting
- Secure branch networking
- Network verification and troubleshooting

---

## Project Files
- Cisco Packet Tracer topology (.pkt)
- Router configurations
- Verification screenshots
- Tunnel verification evidence

---

## Author
Samreen Zahid Hasan Khan