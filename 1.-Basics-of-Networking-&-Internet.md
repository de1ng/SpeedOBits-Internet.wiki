LAN/MAN/WAN
CAT5
RJ45
Router Switch WiFi
Browser, IP configuration, IP Class
PPPoE configuration
WiFi Configuration - SSID, user, password
LAN Cabling
PING TEST
How to check IP, Subnet, Gateway, DNS
What is DNS, DHCP
OLT, ONU, Server, RACK
Network Visibility
POP Visit

# Understanding the Need for Networking

**What is a Network?**

A network is defined as a two or more independent devices or computers that are linked to share resources (such as printers and CDs), exchange files, or allow electronic communications.

For example, the computers on a network may be linked through telephone lines, cables, satellites, radio waves, or infrared light beams.

The two very common types of network include:

Local Area Network (LAN)
Wide Area Network (WAN)

[What is LAN MAN WAN ?](https://www.guru99.com/lan-vs-wan.html)

From OSI reference model, the layer 3, i.e., Network layer is involved in networking. This layer is responsible for packet forwarding, routing through intermediate routers, recognizing and forwarding local host domain messages to transport layer (layer 4), etc.

The network operates by connecting computers and peripherals using two pieces of equipment include routing and switches. If two devices or computers are connected on the same link, then there is no need for a network layer.

[Types of Computer Networks](https://www.guru99.com/types-of-computer-network.html)

**Internetworking Devices used on a network**

For connecting internet, we require various internetworking devices. Some of the common devices used in building up Internet are.

**NIC**: Network Interface Card or NIC are printed circuit boards that are installed in workstations. It represents the physical connection between the workstation and network cable. Although NIC operates at the physical layer of the OSI model, it is also considered as a data link layer device. Part of the NIC's is to facilitate information between the workstation and the network. It also controls the transmission of data onto the wire

**Hubs**: A hub helps to extend the length of a network cabling system by amplifying the signal and then re-transmitting it. They are basically multiport repeaters and not concerned about the data at all. The hub connects workstations and sends a transmission to all the connected workstations.

**Bridges**: As network grow larger, they often get difficult to handle. To manage these growing network, they are often divided into smaller LANs. These smaller LANS are connected to each other through bridges. This helps not only to reduce traffic drain on the network but also monitors packets as they move between segments. It keeps the track of the MAC address that is associated with various ports.

**Switches**: Switches are used in the option to bridges. It is becoming the more common way to connect network as they are simply faster and more intelligent than bridges. It is capable of transmitting information to specific workstations. Switches enable each workstation to transmit information over the network independent of the other workstations. It is like a modern phone line, where several private conversation takes place at one time.

**Routers**: The aim of using a router is to direct data along the most efficient and economical route to the destination device. They operate at Network layer 3, which means they communicate through IP address and not physical (MAC) address. Routers connect two or more different networks together, such as an Internet Protocol network. Routers can link different network types such as Ethernet, FDDI, and Token Ring.

**Wireless Local Area Networks**

Wireless technology was first introduced in the 90's. It is used to connect devices to a LAN. Technically it is referred as 802.11 protocol.

**What is WLAN or Wireless Local Area Networks ?**

WLAN is a wireless network communication over short distances using radio or infrared signals. WLAN is marketed as a Wi-Fi brand name.

Any components that connect to a WLAN is considered as a station and falls into one of two categories.

**Access point (AP)**: AP transmit and receive radio frequency signals with devices able to receive transmitted signals. Usually, these devices are routers.

**Client**: It may comprise a variety of devices like workstations, laptops, IP phones, desktop computers, etc. All work-stations that are able to connect with each other are known as BSS ( Basic Service Sets).

**Examples of WLAN includes,**

WLAN adapter
Access point (AP)
Station adapter
WLAN switch
WLAN router
Security Server
Cable, connectors and so on.

**Types of WLAN**

Infrastructure
Peer-to-peer
Bridge
Wireless distributed system

**Major difference between WLAN and LANs**

* Unlike CSMA/CD (carrier sense multiple access with collision detect), which is used in Ethernet LAN. WLAN uses CSMA/CA (carrier sense multiple access with collision avoidance) technologies.

* WLAN uses Ready To Send (RTS) protocol and Clear To Send (CTS) protocols to avoid collisions.

* WLAN uses a different frame format than wired Ethernet LANs use. WLAN requires additional information in the Layer 2 header of the frame.


**WLAN Important Components**

WLAN rely very much on these components for effective wireless communication,

* Radio Frequency Transmission
* WLAN Standards
* ITU-R Local FCC Wireless
* 802.11 Standards and Wi-Fi protocols
* Wi-Fi Alliance

Let see this one-by-one,

**Radio Frequency Transmission**

Radio frequencies range from the frequencies used by cell phones to the AM radio band. Radio frequencies are radiated into the air by antennas that create radio waves.

The following factor can influence radio frequency transmission,

* Absorption- when radio waves bounce off the objects
* Reflection- when radio waves strike an uneven surface
* Scattering- when radio waves absorbed by objects

**WLAN Standards**

To establish WLAN standards and certifications, several organizations have stepped forward. Organization has set regulatory agencies to control the use of RF bands. Approval is taken from all the regulatory bodies of WLAN services before any new transmissions, modulations and frequencies are used or implemented.

**WiFi protocols and 802.11 Standards**

IEEE 802.11 WLAN uses a media access control protocol called CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance)

A wireless distribution system allows the wireless interconnection of access points in an IEEE 802.11 network.

The IEEE (Institute of Electrical and Electronic Engineers) 802 Standard comprises a family of networking standards that cover the physical layer specifications of technologies from Ethernet to wireless. The IEEE 802.11 uses the Ethernet protocol and CSMA/CA for path sharing.

The IEEE have defined a various specification for WLAN services( as shown in table). For instance, 802.11g applies to wireless LANs. It is used for transmission over short distances at up to 54-Mbps in the 2.4 GHz bands. Similarly, one can have an extension to 802.11b that applies to wireless LANS and provides 11 Mbps transmission (with a fallback to 5.5, 2 and 1-Mbps) in the 2.4 GHz band. It uses only DSSS ( Direct Sequence Spread Spectrum).

The below table shows different wi-fi protocols and data rates.

![wi-fi protocols](https://www.guru99.com/images/ccna/061516_1051_Introductio10.png)

**WLAN Security**

Network security remains an important issue in WLANs. As a precaution, random wireless clients must usually be prohibited from joining the WLAN.

WLAN is vulnerable to various security threats like,

Unauthorized access
MAC and IP spoofing
Eavesdropping
Session Hijacking
DOS ( denial of service) attack

In this CCNA tutorial, we will learn about Technologies used to Secure WLAN from vulnerabilities,

**WEP (Wired Equivalent Privacy)**: To counter security threats WEP is used. It delivers security to WLAN, by encrypting the message transmitted over the air. Such that only the receivers having the correct encryption key can decrypt the information. But it is considered as a weak security standard, and WPA is a better option compared to this.

**WPA/WPA2 ( WI-FI Protected Access)**: By introducing TKIP ( Temporal Key Integrity Protocol) on wi-fi, security standard is enhanced further. TKIP is renewed on a regular basis, making it impossible to steal. Also, data integrity is enhanced through the use of a more robust hashing mechanism.

**Wireless Intrusion Prevention Systems / Intrusion Detection Systems**: It is a device that monitors the radio spectrum for the presence of unauthorized access points.

**There are three deployment models for WIPS,**

* AP (Access Points) performs WIPS functions part of the time, by alternating them with its regular network connectivity functions
* The AP (Access Points) has dedicated WIPS functionality built into it. So it can perform WIPS functions and network connectivity functions all the time
* WIPS deployed through dedicated sensors instead of the APs

**Implementing WLAN**

While implementing a WLAN, access point placement can have more effect on throughput than standards. The efficiency of a WLAN can be affected by three factors,

* Topology
* Distance
* Access point location.

In this CCNA tutorial for beginners, we will learn how WLAN can be implemented in two ways,

**Ad-hoc mode**: In this mode, the access point is not required and can be connected directly. This setup is preferable for a small office (or home office). The only drawback is that the security is weak in such mode.

**Infrastructure mode**: In this mode, the client can be connected through the access point. Infrastructure mode is categorized in two modes:

**Basic Service Set (BSS)**: BSS provides the basic building block of an 802.11 wireless LAN. A BSS comprises of a group of computers and one AP (Access Point), which links to a wired LAN. There are two types of BSS, independent BSS, and Infrastructure BSS. Every BSS has an id called the BSSID.( it is the Mac address of the access point servicing the BSS).

**Extended Service Set (ESS)**: It is a set of connected BSS. ESS allows users especially mobile users to roam anywhere within the area covered by multiple AP's (Access Points). Each ESS has an ID known as SSID.

**IP address classes**

IP address classes are categorized into different types:

Class Categories

To communicate over the internet/public, private ranges of IP addresses are as per below.

**Public IP Address Class**

**Private IP Address Class**
 
![IP Address Category](https://i0.wp.com/ipwithease.com/wp-content/uploads/2018/07/img_5b5f52b5ec2f1.png?w=708&ssl=1)

**Subnet and Subnet Mask**

For any organization, you might require a small network of several dozen standalone machines. For that, one must require setting up a network with more than 1000 hosts in several buildings. This arrangement can be made by dividing the network into subdivision known as Subnets.

The size of network will affect,

Network class you apply for

Network number you receive

IP addressing scheme you use for your network

Performance can be adversely affected under heavy traffic loads, due to collisions and the resulting retransmissions. For that subnet masking can be a useful strategy. Applying the subnet mask to an IP address, split IP address into two parts extended network address and host address.

Subnet mask helps you to pinpoint where the end points on the subnet are if you are provided within that subnet.

Different class has default subnet masks,

Class A- 255.0.0.0

Class B- 255.255.0.0

Class C- 255.255.255.0