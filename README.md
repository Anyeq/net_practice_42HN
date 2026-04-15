*This project has been created as part of 42 curriculum by asando.*

# NetPractice

## Desciption

**NetPractice** is an exercise that teach us to understand the basic of Networking, in this project we are going to configure IP-Address, connect devices through a router, and understand the role of gateway within network.

## Instruction

**Note** : This Project was done using net_practice.1.9 at any time the subject could change

To be able to do the project. Do the following step:

1. Download the provided net_practice.1.9.tgz file on the subject page (NetPractice) on Intra
2. Extract the zip file using `tar -xzf net_practice.1.9.tgz`
3. Go inside the folder net_practice.1.9
4. Run `bash run.sh` it will open the browser and the program will run on your browser
5. Choose Training for training purpose or Evaluation for evaluation session
6. To export configuration for submission requirement click on Get my config button on each level after successfully complete the task

## Resources
- [IBM Documentation](https://www.ibm.com/docs/en/aix/7.2.0?topic=protocol-tcpip-addressing) - TCP/IP Addressing
- [Elektronik-Kompendium](https://www.elektronik-kompendium.de/sites/net/0907201.htm) - Subnet Masks
- [Wikipedia](https://de.wikipedia.org/wiki/Subnetz) - Subnet Masks
- [Wikipedia](https://en.wikipedia.org/wiki/Default_gateway) - Default gateways
- [PowerCert Animated Videos](https://www.youtube.com/watch?v=s_Ntt6eTn94&list=PLCXqoZAc8-tzD5N5oCyIyEcMg_NDs6o7C) - Animated videos about Network devices (Routers, Switches, Hub) and networking
- [GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/) - OSI Layers

### TCP/IP Addressing

TCP/IP addressing assigns every device a unique IP address so data can be routed across networks. It uses network + host structure, subnet masks, and routing rules to deliver packets to the correct destination.

An IP address is a 32‑bit number (IPv4) that identifies a device on a network.

It has two parts:
Network portion — identifies the subnet
Host portion — identifies the device within that subnet

Example:
192.168.1.42 with mask /24

Network: 192.168.1.0
Host: 42

### Subnet Masks

The subnet mask defines how many bits belong to the network.

Examples:
/24 → 255.255.255.0
/16 → 255.255.0.0
/30 → 255.255.255.252

CIDR notation (/24) is simply the count of network bits.

### Default gateways

A default gateway is the router a host uses to reach other networks.

Example:
Host: 10.0.0.5/24  
Gateway: 10.0.0.1

If the destination is not in 10.0.0.x, the packet goes to the gateway.

### Routing Tables

Routers use routing tables to decide where to send packets.

A routing entry could contain this information:

1. Destination network
2. Subnet mask
3. Next hop (router IP)
4. Interface

Example:
192.168.2.0/24 → 10.0.0.1

### OSI Layers

The OSI model describes how data moves from one device to another.
It has 7 layers, from physical signals up to applications.

1. Physical Layer
Transmits raw bits (0s and 1s) over a physical medium.

Examples:
Cables (Ethernet, fiber, coax)
Electrical signals
Hubs
Network interface physical connectors

2. Data Link Layer
Moves frames between devices in the same network.
Handles MAC addresses and error detection.

Examples:
Switches
MAC addresses
Ethernet frames
ARP

3. Network Layer
Routes packets between different networks.

Examples:
Routers
IP addresses
Routing tables
ICMP (ping)

4. Transport Layer
Provides end‑to‑end communication between applications.

Examples:
TCP (reliable)
UDP (fast, no guarantee)
Ports (80, 443, 22, etc.)

5. Session Layer
Manages sessions between applications.

Examples:
Authentication sessions
API sessions
Checkpointing

6. Presentation Layer
Translates, encrypts, compresses data.

Examples:
SSL/TLS
Data formats (JSON, XML)
Encryption/decryption

7. Application Layer
Provides services directly to the user or software.

Examples:
HTTP
DNS
FTP
SMTP

### Network Devices (Router and Switch)

1. Routers

A router connects multiple networks and decides where packets should go.
It uses IP addresses and routing tables to forward traffic between subnets.

What a router does:
Connects different networks (e.g., home LAN ↔ Internet)
Uses IP addresses
Chooses the best path for packets
Forwards packets to the next hop
Can perform NAT, firewalling, DHCP (in real life)

Example:
Home router connects:
192.168.1.x → the Internet.

2. Switch

A switch connects devices inside the same LAN.
It uses MAC addresses to forward frames only to the correct port.

What a switch does:
Connects devices within one subnet
Uses MAC addresses
Builds a MAC address table
Sends frames only to the correct device
Reduces unnecessary traffic

Example:
A switch connects:
PC1 ↔ PC2 ↔ PC3 inside 192.168.1.0/24.

## Submission Details
On the root there is 10 json files that contain the configuration of each level (level 1 - 10) that successfully passed.

## Author
| Login | Profile |
|---|---|
|asando | 42 Student |
