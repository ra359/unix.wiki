# Networking Concepts and Protocols
## The OSI Model and Number Systems

```
+---------+--------------+--------------------------------------------------------------------+
| Layer 7 | Application  | network-related programs that send/rcv traffic                     |
|         |              | DNS/DHCP/FTP/SMTP/SSH/LDAP/HTTP/HTTPS/...                          |
+---------+--------------+--------------------------------------------------------------------+
| Layer 6 | Presentation | compression/encryption, no modern protocols operate at L6          |
+---------+--------------+--------------------------------------------------------------------+
| Layer 5 | Session      | sockets, establish/maintain/terminate connections between programs |
+---------+--------------+--------------------------------------------------------------------+
| Layer 4 | Transport    | TCP segment/UDP datagram                                           |
+---------+--------------+--------------------------------------------------------------------+
| Layer 3 | Network      | packets                                                            |
+---------+--------------+--------------------------------------------------------------------+
| Layer 2 | Data Link    | frames                                                             |
+---------+--------------+--------------------------------------------------------------------+
| Layer 1 | Physical     |                                                                    |
+---------+--------------+--------------------------------------------------------------------+
```

### Layer 7 - Application
  - programs that initiate network traffic or receives it
  - APIs (Application Program Interfaces) live in L7
  - DNS, DHCP, IMAP, SMTP, LDAP, HTTP, HTTPS, SNMP,...
  - L7 prepares traffic that is sent or received




