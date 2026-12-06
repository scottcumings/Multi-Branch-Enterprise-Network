# Multi-Branch Enterprise Network

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet_Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![OSPF](https://img.shields.io/badge/Routing-OSPF-00897B?style=for-the-badge)
![IPsec](https://img.shields.io/badge/VPN-IPsec-7C3AED?style=for-the-badge)
![AES-256](https://img.shields.io/badge/Encryption-AES--256-2563EB?style=for-the-badge)
![Cisco IOS](https://img.shields.io/badge/Cisco_IOS-15.1-475569?style=for-the-badge)
![Status](https://img.shields.io/badge/Implementation-Complete-22C55E?style=for-the-badge)
[![Download Simulation](https://img.shields.io/badge/Download-Simulation-2EA44F?style=for-the-badge&logo=github)](../../releases/latest/download/Multi_Branch_Enterprise.pkt)

<img src="koi/koi.gif" width="100%" alt="Animated Koi Fish" />

<p align="center">
  <sub>Animated koi powered by <a href="https://github.com/yalongwastaken/git-koi">Git Koi</a> by yalongwastaken, with custom pigmentation, growth and swimming behaviour.</sub>
</p>

## Project Overview

This project demonstrates the design, implementation, and security evaluation of a multi-branch enterprise network using Cisco Packet Tracer. The network consists of a corporate headquarters and two branch offices interconnected through Wide Area Network (WAN) links.

Open Shortest Path First (OSPF) provides dynamic routing between the three locations, while site-to-site Internet Protocol Security (IPsec) VPNs protect inter-office communications using AES-256 encryption.

The project also incorporates a centralized corporate intranet server and evaluates network connectivity, encrypted communication, WAN link failure, and network recovery.

## Project Objectives

- Design a functional multi-branch enterprise network.
- Develop a structured IP addressing and subnetting scheme.
- Implement OSPF dynamic routing across multiple locations.
- Establish site-to-site IPsec VPN tunnels.
- Protect inter-office communications using encryption.
- Provide centralized access to corporate intranet resources.
- Evaluate network behavior during WAN link failure and restoration.
- Document network configurations and experimental results.

## Network Topology

![Enterprise Network Topology](Screenshots/37_Final_Enterprise_Network_Topology.png)

The network follows a hub-and-spoke architecture, with the headquarters acting as the central routing and VPN termination point for both branch offices.

### Network Architecture

| Location | Infrastructure | LAN Subnet |
|---|---|---|
| Headquarters | Router, switch, two PCs, corporate server | 192.168.10.0/24 |
| Branch Office 1 | Router, switch, two PCs | 192.168.20.0/24 |
| Branch Office 2 | Router, switch, two PCs | 192.168.30.0/24 |

## Hardware and Software

### Simulated Hardware

| Device | Model | Quantity |
|---|---|---:|
| Router | Cisco 2911 | 3 |
| Switch | Cisco 2960-24TT | 3 |
| Workstation | PC-PT | 6 |
| Server | Server-PT | 1 |
| Copper straight-through cable | Ethernet | 10 |
| Copper crossover cable | Ethernet | 2 |

### Software and Technologies

- Cisco Packet Tracer
- Cisco IOS 15.1 (routers)
- Cisco IOS 15.0 (switches)
- Cisco IOS Command Line Interface (CLI)
- IPv4
- OSPF
- IPsec
- Internet Key Exchange version 1 (IKEv1)
- AES-256 encryption
- Internet Control Message Protocol (ICMP)
- Hypertext Transfer Protocol (HTTP)
- HTML

## IP Addressing Scheme

### Router Interfaces

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| HQ-Router | G0/0 | 192.168.10.1 | 255.255.255.0 |
| HQ-Router | G0/1 | 10.0.0.1 | 255.255.255.252 |
| HQ-Router | G0/2 | 10.0.0.5 | 255.255.255.252 |
| B1-Router | G0/0 | 192.168.20.1 | 255.255.255.0 |
| B1-Router | G0/1 | 10.0.0.2 | 255.255.255.252 |
| B2-Router | G0/0 | 192.168.30.1 | 255.255.255.0 |
| B2-Router | G0/1 | 10.0.0.6 | 255.255.255.252 |

### End Devices

| Device | IP Address | Default Gateway |
|---|---|---|
| HQ-PC1 | 192.168.10.2 | 192.168.10.1 |
| HQ-PC2 | 192.168.10.3 | 192.168.10.1 |
| HQ-Server | 192.168.10.4 | 192.168.10.1 |
| B1-PC1 | 192.168.20.2 | 192.168.20.1 |
| B1-PC2 | 192.168.20.3 | 192.168.20.1 |
| B2-PC1 | 192.168.30.2 | 192.168.30.1 |
| B2-PC2 | 192.168.30.3 | 192.168.30.1 |

All end devices use a /24 subnet mask.

### WAN Networks

| WAN Link | Network | Connected Locations |
|---|---|---|
| WAN Link 1 | 10.0.0.0/30 | Headquarters and Branch 1 |
| WAN Link 2 | 10.0.0.4/30 | Headquarters and Branch 2 |

## OSPF Dynamic Routing

OSPF was implemented as the Interior Gateway Protocol (IGP) to dynamically distribute routing information between the three enterprise locations.

All routers operate within OSPF Area 0 using process ID 1.

| Router | OSPF Router ID |
|---|---|
| HQ-Router | 1.1.1.1 |
| B1-Router | 2.2.2.2 |
| B2-Router | 3.3.3.3 |

LAN-facing interfaces were configured as passive interfaces to prevent unnecessary OSPF neighbor discovery traffic within local networks while continuing to advertise their respective LAN subnets.

Successful OSPF adjacency formation, route propagation, route withdrawal, and route restoration were verified during experimental testing.

## Site-to-Site IPsec VPNs

Two site-to-site IPsec VPNs were established to protect communications between the headquarters and branch offices.

| VPN | Endpoints |
|---|---|
| VPN 1 | HQ-Router and B1-Router |
| VPN 2 | HQ-Router and B2-Router |

### IKE Phase 1 Configuration

| Parameter | Configuration |
|---|---|
| IKE Version | IKEv1 |
| ISAKMP Policy | 10 |
| Encryption | AES-256 |
| Hash Algorithm | SHA-1 |
| Authentication | Pre-shared key |
| Diffie-Hellman Group | 5 |
| Security Association Lifetime | 86,400 seconds |

### IPsec Phase 2 Configuration

| Parameter | Configuration |
|---|---|
| Transform Set | ENTERPRISE-IPSEC |
| Security Protocol | ESP |
| Encryption | AES-256 |
| Authentication Algorithm | HMAC-SHA-1 |
| Mode | Tunnel |
| Security Association Lifetime | 3,600 seconds |
| Perfect Forward Secrecy | Not enabled |

Extended access control lists were used to identify traffic requiring IPsec protection. Crypto maps were applied to the appropriate WAN-facing interfaces.

Branch-to-branch traffic is routed through the headquarters, where it is decrypted and subsequently re-encrypted for transmission through the destination branch's VPN tunnel.

## Corporate Intranet

A centralized corporate intranet server was implemented at the headquarters to demonstrate practical application-layer communication across the enterprise network.

The intranet provides information about the network infrastructure and implemented technologies.

**Server address:** 192.168.10.4

**Intranet URL:** http://192.168.10.4

The intranet was successfully accessed from both branch offices. IPsec packet counters were examined to verify that inter-office HTTP traffic was processed by the VPN tunnels.

The HTML source code is available in [Server/index.html](Server/index.html).

## Testing and Validation

The network was evaluated through a series of controlled experiments.

| Experiment | Result |
|---|---|
| Local and inter-office connectivity | Successful |
| OSPF neighbor establishment | Successful |
| Dynamic route propagation | Successful |
| IKE security association establishment | Successful |
| IPsec security association establishment | Successful |
| Headquarters-to-branch encrypted communication | Successful |
| Branch-to-branch encrypted communication | Successful |
| Corporate intranet access | Successful |
| HTTP traffic protection over WAN links | Successful |
| WAN link failure detection | Successful |
| OSPF route withdrawal | Successful |
| Unaffected branch connectivity | Maintained |
| WAN link restoration | Successful |
| Post-recovery connectivity | Successful |
| Post-recovery VPN communication | Successful |

### Connectivity Testing

ICMP echo requests were used to evaluate communication between enterprise locations.

| Test | Packets Sent | Packets Received | Packet Loss |
|---|---:|---:|---:|
| HQ to Branch 1 (initial VPN test) | 4 | 2 | 50% |
| HQ to Branch 2 (initial VPN test) | 4 | 2 | 50% |
| HQ to Branch 1 (repeat test) | 4 | 4 | 0% |
| HQ to Branch 2 (repeat test) | 4 | 4 | 0% |
| Branch 1 to Branch 2 | 4 | 4 | 0% |
| Branch 2 to Branch 1 | 4 | 4 | 0% |

Initial packet loss was observed during VPN establishment. Subsequent connectivity tests demonstrated successful communication without packet loss.

### HTTP Traffic Encryption

IPsec counters were recorded before and after accessing the corporate intranet from both branch offices.

| Measurement | VPN 1 | VPN 2 |
|---|---:|---:|
| Encrypted packets before HTTP test | 7 | 7 |
| Encrypted packets after HTTP test | 11 | 11 |
| Additional encrypted packets | 4 | 4 |
| Decrypted packets before HTTP test | 23 | 17 |
| Decrypted packets after HTTP test | 29 | 22 |
| Additional decrypted packets | 6 | 5 |

The increase in IPsec packet counters demonstrates that inter-office intranet communications were processed by the configured VPN tunnels.

### WAN Link Failure and Recovery

A controlled WAN failure was simulated by administratively disabling interface G0/1 on the headquarters router.

The experiment evaluated OSPF route withdrawal, connectivity isolation, and subsequent network recovery.

| Network Condition | HQ to Branch 1 Packet Loss | HQ to Branch 2 Packet Loss |
|---|---:|---:|
| Normal operation | 0% | 0% |
| WAN Link 1 failure | 100% | 0% |
| WAN Link 1 restored | 0% | 0% |

During the failure, the route to Branch Office 1 was withdrawn while Branch Office 2 remained operational.

Following interface restoration, OSPF neighbor relationships and routing information were successfully restored.

### Post-Recovery VPN Verification

| Measurement | VPN 1 | VPN 2 |
|---|---:|---:|
| Encrypted packets before failure experiment | 11 | 11 |
| Encrypted packets after recovery | 18 | 22 |
| Decrypted packets before failure experiment | 29 | 22 |
| Decrypted packets after recovery | 36 | 33 |
| Additional encrypted packets | 7 | 11 |
| Additional decrypted packets | 7 | 11 |
| IKE state | QM_IDLE | QM_IDLE |
| Inbound ESP SA | ACTIVE | ACTIVE |
| Outbound ESP SA | ACTIVE | ACTIVE |

The recorded counter increases encompass the failure and recovery experiment. Active security associations and successful post-recovery connectivity demonstrate the operational restoration of VPN communication within the simulation.

Experimental screenshots are available in the [Screenshots](Screenshots/) directory.

## Security Considerations and Limitations

The project implements several network security mechanisms:

- AES-256 encryption for inter-office communications.
- Pre-shared key authentication between VPN peers.
- IPsec ESP tunnel mode.
- Extended ACLs for VPN traffic selection.
- Passive OSPF interfaces on local networks.
- Separate LAN subnets for each enterprise location.

However, the following limitations must be considered:

- IKEv1, SHA-1, and Diffie-Hellman Group 5 are legacy cryptographic technologies.
- Perfect Forward Secrecy is not enabled.
- Anti-replay protection was not demonstrated in the simulation.
- Independent cryptographic integrity verification was not demonstrated.
- The hub-and-spoke architecture introduces a central point of failure.
- No redundant WAN links are implemented.
- Branch-to-branch communications are decrypted and re-encrypted at the headquarters.
- Additional device hardening and management-plane security would be required in a production environment.
- Cisco Packet Tracer does not reproduce every behavior of physical networking hardware.

The project demonstrates network functionality and security concepts within a simulated environment rather than production-level security assurance.

## Repository Structure

```text
Multi-Branch-Enterprise-Network/
|
|-- Configurations/
|   |-- HQ-Router.txt
|   |-- B1-Router.txt
|   |-- B2-Router.txt
|   |-- HQ-Switch.txt
|   |-- B1-Switch.txt
|   |-- B2-Switch.txt
|
|-- Screenshots/
|   |-- Experimental verification screenshots
|
|-- Server/
|   |-- index.html
|
|-- Multi_Branch_Enterprise.pkt
|-- README.md
```

## Reproducing the Project

1. Download the [Cisco Packet Tracer project](Multi_Branch_Enterprise.pkt).
2. Open the file using Cisco Packet Tracer.
3. Allow the network interfaces and OSPF adjacencies to converge.
4. Test connectivity between the headquarters and branch offices using ping.
5. Access the corporate intranet at http://192.168.10.4 from a branch workstation.
6. Examine the router configurations and operational security associations.
7. Repeat the WAN failure and recovery experiment if desired.

### Verification Commands

The following Cisco IOS commands can be used to verify network operation:

```bash
show ip interface brief
show ip route
show ip ospf neighbor
show ip protocols
show crypto isakmp policy
show crypto isakmp sa
show crypto ipsec sa
show crypto map
show access-lists
show running-config
```

## Future Improvements

Potential improvements to the network include:

- Implementing redundant WAN connections.
- Upgrading to IKEv2 and modern cryptographic algorithms.
- Enabling Perfect Forward Secrecy.
- Implementing VLAN-based network segmentation.
- Securing remote device management using SSH.
- Implementing OSPF authentication.
- Introducing firewall and intrusion detection capabilities.
- Evaluating network latency, throughput, and convergence performance.

## Educational Security Disclaimer

All IP addresses, VPN pre-shared keys, and device configurations included in this repository are intended exclusively for educational simulation purposes. The credentials are demonstration values and must not be reused in production environments.
