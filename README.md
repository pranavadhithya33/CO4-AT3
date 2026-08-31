🛡️ SECURE HYBRID NETWORK ARCHITECTURE
Enterprise On-Premises HQ & Cloud VPC Integration with IPsec VPN & Firewalls
📌 Project Overview
This repository contains the complete design, implementation, CLI configuration, and verification suite for a Secure Hybrid Network Architecture built in Cisco Packet Tracer.

It connects an On-Premises Corporate Enterprise HQ with a Cloud Virtual Private Cloud (VPC) over an AES-256 Site-to-Site IPsec VPN Tunnel, protected by perimeter Firewalls, Cloud Gateway NACLs, and Role-Based Micro-segmentation (RBAC).

📂 Repository Structure
text
secure_hybrid_network_architecture/
├── README.md                                 # Executive summary & quick start
├── configs/                                  # Cisco CLI device configuration scripts
│   ├── Edge_ASA_Firewall.cfg                 # Perimeter Firewall configuration
│   ├── Cloud_Gateway_Firewall.cfg            # Cloud Gateway Router & NACL config
│   ├── Core_Router_IDS.cfg                   # Core Inter-VLAN Router & RBAC ACL config
│   ├── Distribution_Switch_RBAC.cfg          # 2960 Switch VLANs & Port Security
│   └── ISP_WAN_Router.cfg                    # Public ISP Internet Simulation router
├── packet_tracer/                            # Cisco Packet Tracer topology & build scripts
│   ├── Hybrid_Network_Architecture.pkt       # Working Packet Tracer topology save file
│   ├── PKT_Build_Script.cli                  # Automated CLI master script
│   └── Topology_Guide.md                     # Hardware inventory & wiring guide
└── documentation/                            # Engineering & Evaluation docs
    ├── ARCHITECTURE_DESIGN.md                # Topology design & NIST compliance
    ├── SECURITY_AND_VPN_CONFIG.md            # IPsec Phase 1/2 & security policies
    └── TESTING_AND_VERIFICATION.md           # Connectivity & security test report
🌐 Network Addressing & VLAN Subnet Schema
Zone / Subnet	IP Subnet Range	Gateway IP	Purpose & Security Policy
HQ VLAN 10 (Executives)	10.1.10.0/24	10.1.10.1	Executive Workstations. Restricted to Web DMZ browsing.
HQ VLAN 20 (Engineering)	10.1.20.0/24	10.1.20.1	Authorized access to Cloud Private DB via IPsec VPN.
HQ VLAN 30 (Management)	10.1.30.0/24	10.1.30.1	SIEM Syslog (10.1.30.100) & RADIUS (10.1.30.200) Servers.
HQ Transit Subnet	10.1.99.0/30	10.1.99.2	Core Router ↔ Perimeter Firewall transit point.
Public ISP WAN Subnet	203.0.113.0/29	203.0.113.2	Public Internet transit for HQ Firewall (203.0.113.1).
Cloud Public Subnet 1	172.16.1.0/24	172.16.1.1	Cloud Public Web Server (172.16.1.10).
Cloud Private Subnet 2	172.16.2.0/24	172.16.2.1	Cloud Private Database (172.16.2.50). VPN Only.
🔌 Hardware Inventory & Connections Matrix
text
[ Local Device ]          [ Port ]     ───── Cable Type ─────  [ Remote Device ]        [ Port ]
Edge_ASA_Firewall         Gig 0/0      Copper Straight-Through  ISP_WAN_Router           Gig 0/0
Edge_ASA_Firewall         Gig 0/1      Copper Straight-Through  Core_Router              Gig 0/1
Core_Router               Gig 0/0      Copper Straight-Through  Distribution_Switch      Gig 0/1
Distribution_Switch       FastEth 0/1  Copper Straight-Through  Exec_PC_V10              FastEth 0
Distribution_Switch       FastEth 0/5  Copper Straight-Through  Eng_PC_V20              FastEth 0
Distribution_Switch       FastEth 0/17 Copper Straight-Through  SIEM_Syslog_Server       FastEth 0
ISP_WAN_Router            Gig 0/1      Copper Straight-Through  Cloud_Gateway            Gig 0/0
Cloud_Gateway             Gig 0/1      Copper Straight-Through  Cloud_Web_Server         FastEth 0
Cloud_Gateway             Gig 0/2      Copper Straight-Through  Cloud_DB_Server          FastEth 0
ISP_WAN_Router            Gig 0/2      Copper Straight-Through  Attacker_PC              FastEth 0
🔒 Security Policy & Technical Highlights
Site-to-Site IPsec VPN Tunnel:
Phase 1 (ISAKMP): AES-256 Encryption, SHA-256 Hashing, Diffie-Hellman Group 14 (2048-bit), Pre-Shared Key (HybridVpnSecret2026!).
Phase 2 (IPsec): ESP-AES-256 + ESP-SHA-HMAC, Encapsulation Tunnel Mode.
Micro-Segmentation & Least Privilege:
Engineering Endpoints (10.1.20.0/24) have exclusive SQL access (172.16.2.50:5432) across the VPN.
Executive Endpoints (10.1.10.0/24) are blocked from database access via Layer 3/4 RBAC ACLs.
Cloud Gateway NACLs & Perimeter Defense:
Public Web Server DMZ allows HTTP (80) / HTTPS (443).
Untrusted WAN Attackers (203.0.113.100) are blocked by Cloud NACLs and perimeter firewalls.
🧪 Security & Verification Test Suite
Test Case	Source Device	Destination	Verification Command	Expected Result	Security Feature Verified
1. VPN Encryption	Eng_PC_V20 (10.1.20.15)	Cloud DB (172.16.2.50)	ping 172.16.2.50	4 Replies Received (0% loss)	Site-to-Site IPsec VPN
2. Web DMZ Access	Exec_PC_V10 (10.1.10.15)	Cloud Web (172.16.1.10)	Web Browser http://172.16.1.10	HTTP 200 OK Web Page	Public DMZ Security
3. RBAC Block	Exec_PC_V10 (10.1.10.15)	Cloud DB (172.16.2.50)	ping 172.16.2.50	Destination Unreachable	Micro-segmentation ACL
4. WAN Attack Block	Attacker_PC (203.0.113.100)	Cloud DB (172.16.2.50)	ping 172.16.2.50	Request Timed Out	Cloud Gateway NACL
