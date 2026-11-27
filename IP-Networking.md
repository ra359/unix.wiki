# Networking Concepts and Protocols
  - Local networking - Ethernet
  - Routing - getting beyond your LAN
  - Segmenting, Ports and Sessions
  - Applications
  - The 7-Layer OSI Model (aka the Networking Stack, every device uses this)
    - Media Layers: L1-L3 - how data is moved from point A to point B
    - Host Layers: L4-L7 - how the data is chopped up and re-assembled for transport and how it is formatted so both sides of the connection can grok the data

## Binary Numbers
  - ones and zeroes
  - a _bit_ is a single 1 or 0
  - a _byte_ is eight bits, for example: ```10010101``` 
  - decimal vs binary (show/talk about this)

## The OSI Model
```
+---------+--------------+-------------------------------------------------------------------+
| Layer 7 | Application  | network-related programs (web browser,...) that send/rcv traffic  |
|         |              | DNS/DHCP/FTP/SMTP/SSH/LDAP/HTTP/HTTPS/...                         |
+---------+--------------+-------------------------------------------------------------------+
| Layer 6 | Presentation | compression/encryption, no modern protocols operate at L6         |
+---------+--------------+-------------------------------------------------------------------+
| Layer 5 | Session      | sockets, establish/maintain/terminate connections between systems |
+---------+--------------+-------------------------------------------------------------------+
| Layer 4 | Transport    | PDU=TCP segments or UDP datagrams                                 |
+---------+--------------+-------------------------------------------------------------------+
| Layer 3 | Network      | PDU=packets; IP addressing, routing                               |
+---------+--------------+-------------------------------------------------------------------+
| Layer 2 | Data Link    | PDU=frames; MAC addresses; CMSA/CD                                |
+---------+--------------+-------------------------------------------------------------------+
| Layer 1 | Physical     | NIC card, cabling, WiFi card, WAP,...                             |
+---------+--------------+-------------------------------------------------------------------+
```
Where PDU is Protocol Data Unit for the layer.

### Layer 7 - Application
  - programs that initiate network traffic or receives it
  - APIs (Application Program Interfaces) live in L7
  - DNS, DHCP, IMAP, SMTP, LDAP, HTTP, HTTPS, SNMP,...
  - L7 prepares traffic that is sent or received

### Layer 6 - Presentation
  - compression/decompression or data
  - encryption/decryption of data
  - no modern protocols live in this layer

### Layer 5 - Session
  - Establishing/maintaining/terminating network connections reside here
  - Sockets reside here - i.e. the endpoints of an active network connection between (2) systems consists of 3 parts
    - IP addresses of each host
    - the source port and destination port (a Layer 4 number that identifies a program/service)
    - the Layer 4 protocol used: TCP or UDP
  - IP addresses exist in L3
  - TCP or UDP ports exist in L4
  - At L5, all of these items are aggregated to connect a client program to a server program between 2 hosts
  - An operating system can manage many simultaneous connections to many other systems (L5)
  - Data generated at this layer is added to what came from L6/L7 then sent to the L4 (Transport)
  - `netstat -an` or `ss -an` shows current connections/sessions

### Layer 4 - Transport
  - Data is encapsulated in a TCP segment or a UDP datagram
  - Large data is chopped up into smaller parts - a process called segmentation
  - A sequence number is embedded in each segment so the receiving system knows how to re-assemble the segments
  - _No segmentation_ in UDP but the data might be chopped up into parts at Layer 3 via fragmentation
  - Both TCP and UDP use _port numbers_: source and destination
  - Ports correspond with a program/service on the server-side
    - TCP examples: HTTP/80, SMTP/25, HTTP/80, HTTPS/443
    - UDP examples: DNS/53, DHCP/67, NTP/123
  - TCP segments and UDP datagrams start with a header. Header+data are sent to L3

        ssh_client:43904 --> ssh_server:22

### Layer 3 - Network
  - L4 uses a container/PDU similar to TCP _segments_ and UDP _datagrams_
  - at L3, these header/data combinations are called _packets_
  - L3 packets are addressed so that they can go from one network to another
  - The addressing protocol in L3 is called IP (Internet Protocol)
  - Each device on a network get a unique IP address
  - An IP address is a _logical address_ assigned by software as opposed to a _physical address_ (MAC addr in L2) which is assigned by the hardware manufacturer
  - IPv4 addresses are 32-bits typically represented as (4) 8-bit numbers
  - The IP header generated at L3 encapsulates the data layer that came from the 4 layers above (including TCP or UDP headers) and sends it to L2

### Layer 2 - Data Link
  - requires a functional L1 network - NICs and a shared medium
  - operates over different type of L1 networks- provides the same capabilities over copper/fiber/wifi
  - data link protocols include
    - Ethernet (copper/fiber IEEE 802.3)
    - WiFi (IEEE 802.11)
    - other protocols: ATM, Frame Relay, FDDI, Token Ring, PPP, HDCL
  - we focus on Ethernet (there are other protocols/standards in L2)
  - Ethernet primarily operates at L2. Its physical signaling (cables, electrical or optical signals, and connectors) are L1
  - LTE (cell phone) has components in L1, L2 and L3.
  - L2 uses _FRAMES_ - format for sending data over a L2 network
  - L2 also uses MAC addresses
    - unique 48-bit hardware value for each device on a network
    - not assigned by software, assigned by the hardware manufacturer of the NIC
    - MAC has (2) parts
      - 1st 24 bits are the _block ID_ or _OUI_: Organizationally Unique Identifier (identifies manufacturer)
      - 2nd 24 bits: _device ID_ which is NIC-specific, combined with OUI makes MAC addr globally unique
  - each L2 ethernet frame is transmitted to the shared physical medium by L1 (L1 converts the data to voltages, RF or light)
  - L2 provides frames, L1 handles the physical transmittion and reception on the shared medium
  - Ethernet frame structure:
    1. Preamble: synchronization signal; a 7-byte field consisting of alternating 1s and 0s (10101010 pattern repeated). It serves as a wake-up call for receiving devices, alerting them that a frame is about to arrive.
```10101010 10101010 10101010 10101010 10101010 10101010 10101010```
    2. SFD: marks the start of a frame; 1-byte field with the pattern ```10101011```. Notice the last two bits are 11 instead of 10—this breaks the pattern and signals "the actual frame starts now!"
       - the Preamble and SFD total 8 bytes and are sometimes considered part of the physical layer rather than the frame itself
    3. Destination MAC addr: recipient's addr (FF:FF:FF:FF:FF:FF to send to all devices on a network or _broadcast_)
    4. Source MAC addr:  sender's addr, address of device sending the frame
    5. Type/Lengh: Protocol type (2 bytes) - which L3 protocol is putting its data inside the frame (usually IP protocol)
    6. Data/Payload: 46-1500 bytes; encapsulated data transmitted by the L3 protocol (usually an IP packet)
    7. Frame Check Sequence (FCS): used to identify errors in a frame; CRC error detection code (checksum)
  - CMSA/CD: Carrier Sense Multiple Access with Collision Detection
    - NIC checks for a carrier on the shared physical medium, if another machine is transmitting, a carrier is detected so the NIC waits until a carrier is not detected, then transmits
    - if a collision is detected via CD, a jam signal is sent by all the devices which detect it, then a random backoff occurs (a period of time where no device send traffic, then sends), if another collision is detected a greater backoff period is tried,...
  - suppose devices are connected to a hub
    - _hubs are L1 devices_ (multi-port repeatee - they receive a frame and send it to all over ports)
    - can result in a lot of collisions which need to be sorted out by L2
  - _switches are L2 devices_
    - switches understand L2
    - switches maintain a MAC address table
    - sends frames to the correct port which is connected to the device with the dst MAC addr
    - each port is a separate collision domain
  - note that L2 has no visibility into L1, it only sees itself talking via L2 to the remote host (abstraction, only see your layer)
  - web browser (L7) only sees that it's talking to a web server at L7
  - 

```
+-------------------+--------------------------------------------------------------+-----------------------+
|                   |              Layer 2 Ethernet Frame                          |                       |
+----------+--------+-------------+---------+---------+------------------+---------+-----------------------+
| Preamble |   SFD  |   MAC Dst   | MAC Src | Eth Type| Data and padding |   FCS   | Interpacket Gap (IPG) |
| 7 bytes  | 1 byte |   6 bytes   | 6 bytes | 2 bytes |   46-1500 bytes  | 4 bytes |       12 bytes        |
+----------+--------+-------------+---------+---------+------------------+---------+-----------------------+
|                   |           MAC Header            |                                                    |
+----------+--------+-------------+---------+---------+------------------+---------+-----------------------+
|                                   Layer 1 Ethernet Frame                                                 |
+-------------------+--------------------------------------------------------------+-----------------------+
```
  - 



  - transfers data between nodes on a physical network link
  - also provides the means to detect and correct errors that may occur at the physical layer
  - concerned with the local delivery of _frames_ between nodes on a local network (frames do _not_ cross the boundaries of the local network)
  - inter-network routing and global addressing (IPs) exist on higher layers
  - data-link protocols to focus on local delivery using MAC addresses
  - L2 is where media arbitration occurs when multiple devices/programs are using the medium simultaneously - can detect and recover from collisions, or provide mechanisms to reduce or prevent them
  - L2 is _not_ concerned about the final destination, next-hop only
  - Examples of data link protocols are Ethernet (copper/fiber IEEE 802.3), WiFi (IEEE 802.11), ATM, Frame Relay, PPP
  - L2 is independent of the physical layer (L1)
  - The Data Link layer/L2 responds to service requests from the Network layer/L3
  - In turn L2 issues service requests to the Physical layer/L1
  - many Data Link protocols do not have acks for successful frame reception/acceptance, may not perform checks for transmission errors either instead leaving that up to protocols in higher layers
  - the frame header contains the src/dst MAC addresses - which device originated the frame and which devies is expected to receive and process it
  - The data link layer is often divided into two sublayers:
    - Logical Link Control/LLC
      - multiplexes protocols running at the top of the data link layer
      - optionally provides flow control, acknowledgement and error notification
      - provides addressing and control of the data link
      - specifies which mechanisms are to be used for addressing stations over the transmission medium and for controling the data exchanged between the two devices
    - Media Access Control/MAC
      - sublayer that determines who is allowed to access the media at any one time (via CMSA/CD)
      - performs frame synchronization, which determines the start and end of each frame of data in the transmission bitstream

  - delivers frames between nodes on the same network
  - L2 includes the NIC, MAC address, frame and switch
  - Container type is called a _frame_
  - It is the only layer in the OSI model that contains sub-layers
    - xxx
    - xxx
  - The NIC (Network Interface Card)
    each device on a network needs a unique identifier - the MAC address
    Media Access Control addr
    Every manufacturer has their own block of MACs to burn into their NICs (assigned by IEEE)
    MAC is burned into read-only mem (ROM chip).

  - the protocols of the data link layer respond to service requests from the network layer, and perform their function by issuing service requests to the physical layer
  - Examples of data link protocols are Ethernet (copper/fiber IEEE 802.3), WiFi (IEEE 802.11), ATM, and Frame Relay
  -  Inter-network routing and global addressing are higher-layer functions - this allowa data-link protocols to focus on local delivery, addressing, and media arbitration
  - data link layer is analogous to a neighborhood traffic cop; it endeavors to arbitrate between parties contending for access to a medium, without concern for their ultimate destination
  - When devices attempt to use a medium simultaneously, frame collisions occur. Data-link protocols specify how devices detect and recover from such collisions, and may provide mechanisms to reduce or prevent them

### Layer 1 - Physical
  - Overview
    - physical _shared_ medium
    - _standards_ for transmitting and receiving data on the medium
    - no access control
    - no uniquely identified devices (everything is broadcasted/transmitted on the physical medum)
  - simplest example: 2 PC NICs connected to each other with an ethernet cable
  - Physical layer standards (specifications) - define how to transmit and receive raw bit streams (ones and zeroes)
    - copper: electrical signals
    - fibre: light signals
    - WiFi: radio waves
    - in each type, things like voltage levels, timings, data rates, max distances, connector types, etc are all defined in the specifications
    - on an ethernet cable, a binary 1 might be +5V while a binary 0 is -5V
    - if you have more than (2) devices, you need a hub or switch
      - hub: all traffic visible to all devices
      - switch: only dst receives the traffic (aside from initial ARP lookup which is cached on the switch)
    - L1 has no Media Access Control, collisions are almost guaranteed, no collision detection (L1 is "dumb")
      - everything is re-transmitted to everything, even collisions (L1 has one broadcast and one collision domain)
      - do not scale well
    - for L1 to be useful we need to L2
  - L1 offers _no_ media access control, L1 transmits any data it rcvs on to the physical medium
    - if both systems send data at the same time, results in a _collision_, signal gets corrupted - this problem is solved by L2

### tcpdump notes
  - The preamble and the 8-bit Start Frame Delimiter (SFD) are stripped away at the physical layer by the Network Interface Card (NIC) hardware before the frame is ever passed up to the operating system's kernel or packet capture libraries like libpcap (which tcpdump uses).
  - Physical Layer Function: The 7-byte (56-bit) preamble consists of alternating 1s and 0s (10101010...). Its sole purpose is to allow the receiving NIC's clock to synchronize with the incoming signal on the wire.
  - Hardware Stripping: Once the NIC detects the Start Frame Delimiter (10101011) right after the preamble, it knows actual data is beginning. The NIC discards both the preamble and SFD, checks the Frame Check Sequence (FCS) at the end of the frame, and copies only the remaining Ethernet frame into system memory.
  - Capture Point: tcpdump operates at the OS level, intercepting packets as they move between the NIC driver and the network stack. By the time tcpdump sees a packet, the first bytes available are the Destination MAC Address (the start of the Layer 2 Ethernet header).
  -  By default, the 4-byte FCS/CRC trailer at the very end of the frame is also stripped by most NICs before tcpdump sees it, though some specialized cards and driver settings can pass the FCS through.






