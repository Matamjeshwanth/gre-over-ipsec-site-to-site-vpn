# gre-over-ipsec-site-to-site-vpn
Secure site-to-site GRE over IPsec VPN with EIGRP

Project Overview 
This project demonstrates a site-to-site VPN using GRE over IPsec between a Headquarters (HQ) network and a Branch Office (BR) network over an untrusted ISP network.
•	GRE is used to create a logical point-to-point tunnel that supports dynamic routing (EIGRP).
•	IPsec is layered on top of GRE to provide encryption, integrity, and authentication.
The result is secure, encrypted, and dynamically routed connectivity between two private LANs over a public network.
________________________________________
Network Topology Explanation
•	HQ and Branch routers are connected to an ISP router acting as the Internet.
•	A GRE tunnel (Tunnel0) is established between HQ and Branch using their public-facing interfaces.
•	IPsec is applied to the WAN interfaces to encrypt GRE traffic.
•	EIGRP runs over the GRE tunnel to exchange internal routes dynamically.

Logical flow:
HQ LAN → HQ Router → GRE Tunnel → IPsec (Encrypted) → ISP → IPsec → GRE Tunnel → BR Router → BR LAN
________________________________________
IP Addressing Table
Device	Interface	IP Address	Purpose
HQ	Fa0/0	12.12.12.1/28	WAN (to ISP)
HQ	Fa0/1	192.168.1.254/24	HQ LAN Gateway
HQ	Tunnel0	192.168.12.1/24	GRE Tunnel
BR	Fa0/1	23.23.23.1/28	WAN (to ISP)
BR	Fa0/0	192.168.2.254/24	Branch LAN Gateway
BR	Tunnel0	192.168.12.2/24	GRE Tunnel
________________________________________

Technologies Used
•	GRE (Generic Routing Encapsulation) – Tunneling protocol for encapsulating routed traffic
•	IPsec (IKEv1) – Encryption and authentication of GRE traffic
o	ISAKMP Phase 1: AES-128, SHA, DH Group 2, Pre-shared key
o	IPsec Phase 2: ESP-AES-256, HMAC-SHA
•	EIGRP (AS 10) – Dynamic routing over GRE tunnel
•	Static Routing – Reachability to remote public peer via ISP
________________________________________
Step-by-Step Configuration 
1.	Configure WAN and LAN IP addressing on HQ and Branch routers.
2.	Add static routes on HQ and Branch to reach the remote public IP via ISP.
3.	Create GRE Tunnel (Tunnel0) with:
o	Tunnel source: WAN interface
o	Tunnel destination: Remote peer public IP
4.	Enable EIGRP over LAN and Tunnel interfaces.
5.	Configure IPsec Phase 1 (ISAKMP policy and pre-shared key).
6.	Configure IPsec Phase 2 (Transform-set).
7.	Create crypto ACL to match GRE and LAN traffic.
8.	Create and apply crypto map on WAN interfaces.
________________________________________
Security Design (Why GRE + IPsec)
•	GRE alone: Supports multicast and routing protocols but provides no encryption.
•	IPsec alone: Provides encryption but does not support multicast or dynamic routing easily.
GRE over IPsec combines both:
•	GRE handles routing and encapsulation
•	IPsec ensures confidentiality, integrity, and peer authentication
Only GRE traffic is encrypted, keeping the design efficient and secure.
________________________________________

Verification & Validation
1.	Tunnel Status
  show ip interface tunnel0
  Tunnel0 is up, line protocol is up
2.	Routing Verification (EIGRP over GRE)
  show ip route
  D 192.168.2.0/24 via 192.168.12.2, Tunnel0
  D 192.168.1.0/24 via 192.168.12.1, Tunnel0
3.	IPsec Status
  show crypto isakmp sa
  QM_IDLE  (ACTIVE)
4.	IPsec Traffic Encryption Proof
  show crypto ipsec sa
  #pkts encaps: increasing
  #pkts decaps: increasing
  This confirms traffic is encrypted and decrypted successfully.
________________________________________
What I Learned
•	Designing secure site-to-site VPNs using GRE over IPsec
•	Practical understanding of IPsec Phase 1 and Phase 2
•	Running dynamic routing protocols securely over public networks
•	Troubleshooting VPNs using crypto and tunnel verification commands
•	Importance of MTU adjustment for GRE + IPsec
________________________________________
Conclusion
This project demonstrates a production-style site-to-site VPN using industry-standard technologies. It reflects real-world enterprise networking practices and highlights secure connectivity, routing design, and hands-on troubleshooting skills.

