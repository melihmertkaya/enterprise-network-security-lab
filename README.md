<div align="center">

# Enterprise Network & Security Engineering Labs

**Enterprise Networking · Network Security · Hands-on Troubleshooting**

![Cisco: Packet Tracer](https://img.shields.io/static/v1?label=Cisco&message=Packet%20Tracer&color=1BA0D7&style=flat-square) ![Network: Routing & Switching](https://img.shields.io/static/v1?label=Network&message=Routing%20%26%20Switching&color=2563EB&style=flat-square) ![Security: ACL & Firewall](https://img.shields.io/static/v1?label=Security&message=ACL%20%26%20Firewall&color=0F766E&style=flat-square)

[Lab progress](#lab-progress) · [Network topology](#latest-topology--lab-04) · [Technical skills](#skills-practiced) · [Next steps](#next-steps)

</div>

---

**Cisco Packet Tracer | Hands-on Networking & Security Portfolio**

| 4 progressive labs | VLAN segmentation | Cisco ASA 5505 |
|:---:|:---:|:---:|
| Routing to firewall integration | Network segmentation | Firewall fundamentals |

A progressive series of simulated enterprise-network labs covering VLAN segmentation, routing, access control, DHCP, NAT/PAT, and Cisco ASA firewall fundamentals. Each lab builds on the previous topology and documents configurations, validation results, troubleshooting, and lessons learned.

> **Environment:** Cisco Packet Tracer. All networks and servers are simulated; this is not a live internet connection or a production deployment.

## Lab Progress

| Lab | Topic | Work performed | Verification |
| --- | --- | --- | --- |
| **[LAB 01](LAB-01-Enterprise-Routing/README.md)** | Enterprise Routing & VLANs | VLAN 10/20, trunking, router-on-a-stick, inter-VLAN and static routing | Baseline connectivity tested |
| **[LAB 02](LAB-02-Extended-ACL/README.md)** | Extended ACL | Applied `BLOCK_VLAN10_TO_VLAN20` inbound on Router1 VLAN 10 subinterface | ACL attachment evidenced; connectivity outcomes reported |
| **[LAB 03](LAB-03-DHCP-NAT/README.md)** | DHCP & NAT/PAT | DHCP for two VLANs, ISP simulation, router-based PAT | DHCP assignments and NAT translations observed |
| **[LAB 04](LAB-04-ASA-Firewall/README.md)** | Cisco ASA 5505 Firewall | Added ASA inside/outside zones, default route and Dynamic PAT; diagnosed addressing errors | Inside PC → ASA **PASS**; outside reachability **UNRESOLVED** |

## Repository structure

```text
LAB-01-Enterprise-Routing/  # baseline topology, Packet Tracer project, evidence
LAB-02-Extended-ACL/        # ACL report and evidence
LAB-03-DHCP-NAT/            # DHCP/NAT report, configuration notes and evidence
LAB-04-ASA-Firewall/        # firewall report and topology
shared-evidence/            # CLI screenshot with unconfirmed lab attribution
```

[Additional CLI screenshot](shared-evidence/router1-cli-session.png) is preserved separately because its exact lab attribution has not been verified.

## Network Evolution

**LAB 01:** Built the enterprise network foundation with VLANs, routing and end hosts.  
**LAB 02:** Introduced traffic restrictions using an extended ACL.  
**LAB 03:** Added automatic host addressing and NAT/PAT through a simulated ISP.  
**LAB 04:** Added a Cisco ASA 5505 firewall and a dedicated inside test PC without replacing the earlier network components.

## Latest Topology — LAB 04

![Actual Cisco Packet Tracer topology after LAB 04](LAB-04-ASA-Firewall/topology.png)

## Skills Practiced

- VLANs, 802.1Q trunks, router-on-a-stick and static routing
- Extended ACLs and traffic filtering
- DHCP pools and client address verification
- NAT/PAT configuration and translation checks
- ASA logical VLAN interfaces, inside/outside zones and security levels
- Troubleshooting with `ping`, `ipconfig`, `show route`, `show nat` and `show xlate`
- Accurate reporting of both successful tests and unresolved issues

## Tools

Cisco Packet Tracer · Cisco IOS CLI · Cisco ASA 5505 CLI

## Lab Scope & Limitations

- IP addresses are lab addresses, not public production services. `203.0.113.0/24` and `198.51.100.0/24` are documentation networks; `198.18.0.0/15` is reserved for benchmarking/testing.
- **LAB 04 is partially completed:** a configured NAT rule and default route do not prove successful end-to-end forwarding.
- The LAB 04 folder contains the actual topology image and its report.
- Packet Tracer `.pkt` files can be added separately when available.

## Next Steps

1. Diagnose ASA traffic forwarding and return-path handling.
2. Verify end-to-end traffic and NAT translations.
3. Add a DMZ and validate its access restrictions in a future lab.

---

<div align="center">

**Melih Mert Kaya** · Network & Cybersecurity Portfolio

[Enterprise Networking](https://github.com/melihmertkaya/enterprise-network-security-lab) · [Packet Analysis](https://github.com/melihmertkaya/Wireshark-Network-Security-Analysis) · [SOC Monitoring](https://github.com/melihmertkaya/Splunk-SIEM-SOC-Monitoring)

</div>
