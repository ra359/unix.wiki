# Networking Concepts and Protocols
## The OSI Model and Number Systems

```
+---------+--------------+-------------------------------------------------------------------+
| Layer 7 | Application  | network-related programs that send/rcv traffic                    |
|         |              | DNS/DHCP/FTP/SMTP/SSH/LDAP/HTTP/HTTPS/...                         |
+---------+--------------+-------------------------------------------------------------------+
| Layer 6 | Presentation | compression/encryption, no modern protocols operate at L6         |
+---------+--------------+-------------------------------------------------------------------+
| Layer 5 | Session      | sockets, establish/maintain/terminate connections between systems |
+---------+--------------+-------------------------------------------------------------------+
| Layer 4 | Transport    | TCP segment/UDP datagram                                          |
+---------+--------------+-------------------------------------------------------------------+
| Layer 3 | Network      | packets                                                           |
+---------+--------------+-------------------------------------------------------------------+
| Layer 2 | Data Link    | frames                                                            |
+---------+--------------+-------------------------------------------------------------------+
| Layer 1 | Physical     |                                                                    |
+---------+--------------+--------------------------------------------------------------------+
```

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
  - L3 uses a container similar to TCP _segments_ and UDP _datagrams_
  - at L4, these header/data combinations are called _packets_
  - L3 packets are addressed so that they can go from one network to another
  - The addressing protocol in this layer is called IP (Internet Protocol)
  - Each device on a network get a unique IP address
  - An IP address is a _logical address_ assigned by software as oposed to a _physical address_ (MAC addr in L2) which is assigned by the hardware manufacturer
  - IPv4 addresses are 32-bits typically represented as (4) 8-bit numbers




