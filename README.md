# 🌐 DHCP Relay & Inter-VLAN Routing Lab (ip helper-address)

<img width="1524" height="1010" alt="image" src="https://github.com/user-attachments/assets/246d64c7-58df-4928-b5df-642bbaf41191" />


🌐 DHCP Relay & Inter-VLAN Routing Lab (ip helper-address)

##📌 Project Overview

This project demonstrates the implementation of DHCP services across multiple subnets using a router configured with DHCP relay (ip helper-address).

The goal is to simulate a real-world enterprise scenario where a centralized DHCP server assigns IP addresses to clients located in different networks.

##1. Introduction
This project presents the design and implementation of a two-site network architecture using Cisco Packet Tracer. The objective is to simulate a realistic enterprise environment consisting of a headquarters (HQ) and a branch office (Branch), interconnected via a routed WAN link.

The network incorporates several key concepts, including VLAN segmentation, dynamic IP address assignment via DHCP, dynamic routing with OSPF, as well as access control rules (ACLs). A failure scenario was also introduced and resolved to demonstrate a diagnostic methodology and the network’s resilience.

This lab highlights practical skills in network design, configuration, segmentation, and troubleshooting within a controlled environment.

##2. Network Topology Design

As illustrated in the diagram, the network is divided into two main sites:

🔹 Headquarters (HQ)

Core switch (aggregation point)
Multiple end-user devices (PCs, laptops)
DHCP server for automatic IP address assignment

🔹 Branch Office (Branch)

Access switch
End-user workstations

🔹 Interconnection

WAN link between the two switches



This link forms the backbone of inter-site communication.

At this stage, only the following elements have been implemented:

Physical connectivity
Logical organization
Equipment placement

No routing or security configuration has been applied yet.


<img width="1196" height="700" alt="image" src="https://github.com/user-attachments/assets/56424a04-6ade-4ad1-aae2-94719db0d009" />


##3. IP Addressing and DHCP

A DHCP server has been configured at the HQ site to automatically assign IP addresses to client devices.

This allows for:

Automatic configuration
Reduced human errors
Centralized IP address management

As shown in the screenshots, the devices receive:

An IP address
A subnet mask
A default gateway

<img width="1197" height="735" alt="image" src="https://github.com/user-attachments/assets/69bb2cf4-860d-4376-99a9-e0e46d082122" />



##4. DHCP Relay Configuration & Routing Implementation

In this stage of the project, inter-network routing and DHCP relay were configured to allow machines located in different subnets to automatically obtain an IP address.

Since DHCP requests are broadcast-based and do not traverse routers, a DHCP relay mechanism was implemented using the Cisco ip helper-address command on the router interface acting as the client network’s gateway.

This configuration converts DHCP broadcast requests into unicast traffic and forwards them to a centralized DHCP server located on another network. As a result, client devices can dynamically receive a complete network configuration (IP address, default gateway, DNS), ensuring efficient communication across different network segments.

This implementation reflects a common architecture in professional environments, particularly in multi-VLAN or multi-site infrastructures, where network services are centralized to improve management, scalability, and security.

<img width="1200" height="741" alt="image" src="https://github.com/user-attachments/assets/11f7132d-2a2b-4952-b388-4b5c790a9da8" />


##5. Testing Phase

Tests were carried out to validate network connectivity.

Tests performed:

Dynamic IP assignment via DHCP
Ping within the same network
Ping between VLANs
Ping between HQ and Branch

<img width="1199" height="720" alt="image" src="https://github.com/user-attachments/assets/88955a74-0e8d-4ae2-9e4d-b4adb4ee37d8" />

<img width="1202" height="464" alt="image" src="https://github.com/user-attachments/assets/7749825a-56fe-467e-8bb1-518f5ee3fc51" />

##6. Identified Issue

As observed during the testing phase:

Incorrect default gateway

👉 Consequences:

Inability to communicate outside the local network
Failure of inter-network connectivity tests

<img width="1200" height="468" alt="image" src="https://github.com/user-attachments/assets/52209ef0-3f2d-42f8-9289-5294fe42dd10" />

<img width="1198" height="495" alt="image" src="https://github.com/user-attachments/assets/544cc357-528d-4b75-87c8-cca8500f20c1" />


##7. Diagnosis and Resolution

To resolve the issue:

Actions taken:

Identification of an incorrect default gateway configuration
Reconfiguration of network settings on the devices
Renewal of IP addresses via DHCP

As noted on page 5:

“Switched to a static IP and then back to DHCP to correct the gateway”

Result:

Correct default gateway assignment
Restoration of communication between networks

<img width="1201" height="452" alt="image" src="https://github.com/user-attachments/assets/2d87c312-a4cb-458a-9e44-ba365ee34ae0" />

<img width="1200" height="456" alt="image" src="https://github.com/user-attachments/assets/b437178d-d186-4b40-812a-364ee78c7dac" />

<img width="1201" height="474" alt="image" src="https://github.com/user-attachments/assets/4c91c025-b85c-4513-b379-771324175ac8" />



##8. Final Validation

Final tests confirmed that:

All devices can communicate with each other

As noted on page 6:

“Repeated the test on all machines: all pings are successful”

This validates:

Proper routing functionality
Correct DHCP configuration
Inter-site communication


Technology Utilized
Cisco Packet Tracer (network simulation)
Cisco IOS CLI (router configuration)
DHCP (Dynamic Host Configuration Protocol)
TCP/IP Networking (subnetting, routing, addressing)
Troubleshooting tools (ping, traceroute, show commands)
Table of Contents
Network Design & Topology
Router Configuration (DHCP Relay)
DHCP Server Configuration
Routing & Traffic Flow Analysis
Troubleshooting Scenarios
Key Takeaways
Future Improvements
Network Design & Topology

This lab simulates a segmented network environment with multiple subnets:

Subnet A: 192.168.10.0/24 (Client network)
Subnet B: 192.168.20.0/24 (Optional expansion)
DHCP Server Network: 192.168.1.0/24

A router is used to:

Route traffic between networks
Act as the default gateway
Relay DHCP requests to the centralized server
Router Configuration (DHCP Relay)

The router is configured to forward DHCP broadcast requests using ip helper-address.

interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.1.10
 no shutdown
🧠 DHCP Relay Discussion

Context:
Lab scenario demonstrating how DHCP operates across different networks when a router blocks broadcast traffic.

Observation:
Clients in a different subnet were unable to obtain an IP address because DHCP requests are broadcast-based and do not cross routers.

Solution Implemented:

Configured ip helper-address on the router interface
Router converts DHCP broadcast into unicast
Forwards request to DHCP server
✅ Key Takeaways
DHCP relies on broadcast traffic, which routers block by default
ip helper-address enables cross-network DHCP communication
Router acts as a relay agent between client and server
Centralized DHCP improves scalability in enterprise environments
🧠 Project Summary

This phase demonstrates a core networking concept used in enterprise environments where services are centralized.

Practical Outcomes:

Understanding of DHCP behavior across subnets
Hands-on experience with Cisco router configuration
Ability to explain packet flow and routing decisions
Development of a structured troubleshooting approach
DHCP Server Configuration

The DHCP server is configured with a scope for the client network:

Network: 192.168.10.0/24
Default Gateway: 192.168.10.1
DNS Server: 8.8.8.8

This allows clients to automatically receive full network configuration.

Routing & Traffic Flow Analysis

The routing table was analyzed to understand how traffic is forwarded between networks.

Commands used:

show ip route
show ip interface

Key observations:

Router determines path based on routing table
DHCP traffic is relayed via unicast after helper configuration
End-to-end connectivity validated using ping and traceroute
Troubleshooting Scenarios

Several issues were simulated and resolved:

Clients not receiving IP addresses
Incorrect ip helper-address configuration
Interface shutdown
DHCP scope mismatch
🧠 Troubleshooting Mindset

This project emphasizes a structured troubleshooting approach:

Check physical/interface status
Validate IP configuration
Verify routing table
Confirm DHCP server availability
Test connectivity
Key Takeaways
Strong understanding of network fundamentals (TCP/IP, DHCP, routing)
Hands-on experience with Cisco CLI
Ability to diagnose and resolve real-world network issues
Demonstrates a methodical and analytical mindset
Future Improvements
Implement VLANs with a Layer 2 switch
Add dynamic routing (OSPF)
Simulate DHCP server failure scenarios
Capture and analyze traffic using Wireshark
👨‍💻 Author

Pedro Parreira
Aspiring IT Support / Network Engineer | CompTIA Security+
