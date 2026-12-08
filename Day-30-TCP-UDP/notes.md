
# Day 30 — TCP & UDP (Transport Layer Protocols)

## 1. Introduction

TCP and UDP are Transport Layer protocols used for communication between applications running on different devices.

They operate at Layer 4 of the OSI Model.

### Why Do We Need TCP and UDP?

When data travels across a network, it needs a mechanism to reach the correct application.

TCP and UDP provide:
- Application-to-application communication.
- Port-based communication.
- Data transport between devices.
- Different methods of handling data delivery.

### Transport Layer

| OSI Layer | Function |
|---|---|
| Layer 7 | Application |
| Layer 6 | Presentation |
| Layer 5 | Session |
| Layer 4 | Transport |
| Layer 3 | Network |
| Layer 2 | Data Link |
| Layer 1 | Physical |

**TCP and UDP work at Layer 4 — Transport Layer.**

---

# PART 1 — TCP (Transmission Control Protocol)

## 2. What is TCP?

TCP stands for Transmission Control Protocol.

It is a connection-oriented Transport Layer protocol that provides reliable and ordered data delivery between devices.

### Important Features

- Connection-oriented protocol.
- Reliable data delivery.
- Uses acknowledgments (ACK).
- Provides error detection.
- Supports retransmission.
- Maintains data order.
- Uses flow control.
- Supports congestion control.

### Where is TCP Used?

Examples:
- HTTP and HTTPS.
- FTP.
- SSH.
- Email protocols.
- Remote administration.

---

## 3. How TCP Works

TCP establishes a connection before transferring application data.

It uses a process called the Three-Way Handshake.

### TCP Three-Way Handshake

```text
        CLIENT                    SERVER
           |                         |
           |------ SYN ------------>|
           |                         |
           |<----- SYN + ACK --------|
           |                         |
           |------ ACK ------------>|
           |                         |
           |                    CONNECTED
           |                         |
           |<---- DATA TRANSFER ---->|
```

### Step 1 — SYN

The client sends a SYN packet to request a connection.

### Step 2 — SYN-ACK

The server responds with SYN and ACK to acknowledge the request.

### Step 3 — ACK

The client sends ACK to confirm the connection.

**Result:** The TCP connection is established.

---

## 4. TCP Connection Termination

TCP normally uses a four-segment exchange to close a connection gracefully.

```text
       CLIENT                    SERVER
          |                         |
          |------ FIN ------------>|
          |                         |
          |<----- ACK --------------|
          |                         |
          |<----- FIN --------------|
          |                         |
          |------ ACK ------------>|
          |                         |
          |                    CLOSED
```

### Important TCP Flags

| Flag | Meaning |
|---|---|
| SYN | Synchronize sequence numbers |
| ACK | Acknowledgment |
| FIN | Finish connection |
| RST | Reset connection |
| PSH | Push data to receiving application |
| URG | Urgent pointer field is significant |

---

## 5. TCP Header

The TCP header contains information required for reliable communication.

Important fields:

| Field | Purpose |
|---|---|
| Source Port | Identifies sending application endpoint |
| Destination Port | Identifies receiving application endpoint |
| Sequence Number | Tracks byte sequence |
| Acknowledgment Number | Identifies next expected byte |
| Data Offset | Specifies TCP header length |
| Flags | Controls connection and data handling |
| Window Size | Supports flow control |
| Checksum | Detects errors in TCP segment and pseudo-header |
| Urgent Pointer | Used with the URG flag |
| Options | Additional TCP parameters |

**Important:** The minimum TCP header size is 20 bytes. With options, it can be up to 60 bytes.

---

# PART 2 — UDP (User Datagram Protocol)

## 6. What is UDP?

UDP stands for User Datagram Protocol.

It is a connectionless Transport Layer protocol that sends datagrams without establishing a connection or guaranteeing delivery.

### Important Features

- Connectionless protocol.
- No connection handshake.
- No delivery acknowledgment mechanism.
- No retransmission mechanism at the UDP layer.
- No built-in ordering guarantee.
- Low protocol overhead.
- Supports application-controlled reliability when required.

### Where is UDP Used?

Examples:
- DNS queries.
- DHCP.
- VoIP.
- Online gaming.
- Live audio and video.
- Streaming applications.

---

## 7. How UDP Works

UDP sends data without establishing a connection first.

### UDP Communication

```text
       CLIENT                    SERVER
          |                         |
          |------ UDP DATA -------->|
          |                         |
          |------ UDP DATA -------->|
          |                         |
          |------ UDP DATA -------->|
          |                         |
          |                    APPLICATION
```

There is no UDP three-way handshake.

**Important:** UDP itself does not guarantee that packets arrive, arrive only once, or arrive in order.

Applications can implement their own reliability mechanisms over UDP.

---

## 8. UDP Header

UDP has a simple header containing four main fields.

| Field | Purpose |
|---|---|
| Source Port | Identifies sending application endpoint |
| Destination Port | Identifies receiving application endpoint |
| Length | Total length of UDP header and data |
| Checksum | Error detection |

### UDP Header Size

- Fixed header size: 8 bytes.
- Minimum UDP datagram size: 8 bytes.
- Maximum theoretical UDP length: 65,535 bytes, including header.

---

# PART 3 — TCP vs UDP

## 9. Difference Between TCP and UDP

| Feature | TCP | UDP |
|---|---|---|
| Full Form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Reliability | Built-in reliable delivery | No delivery guarantee |
| Handshake | Three-way handshake | No handshake |
| Ordering | Maintains byte-stream order | No ordering guarantee |
| Acknowledgment | Yes | No built-in ACK |
| Retransmission | Yes | No built-in retransmission |
| Header Size | 20–60 bytes | 8 bytes |
| Flow Control | Yes | No built-in flow control |
| Congestion Control | Yes | No built-in congestion control |
| Overhead | Higher | Lower |

### Easy Way to Remember

TCP = Reliability + Connection

UDP = Connectionless + Low Overhead

---

# PART 4 — Common Port Numbers

## 10. Important TCP and UDP Ports

| Protocol | Port | Transport |
|---|---:|---|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| FTP Control | 21 | TCP |
| SSH | 22 | TCP |
| Telnet | 23 | TCP |
| SMTP | 25 | TCP |
| DNS | 53 | Usually UDP; TCP also used |
| DHCP Server | 67 | UDP |
| DHCP Client | 68 | UDP |
| TFTP | 69 | UDP |
| POP3 | 110 | TCP |
| NTP | 123 | UDP |
| IMAP | 143 | TCP |
| SNMP | 161 | UDP |
| SNMP Trap | 162 | UDP |
| RDP | 3389 | TCP and UDP |

**Important:**
- DNS commonly uses UDP for standard queries, but also uses TCP for certain operations and responses.
- DHCP uses UDP ports 67 and 68.
- Modern HTTP/3 uses QUIC over UDP port 443.
- Some applications support both TCP and UDP.

---

# PART 5 — Practical Lab

## 11. TCP and UDP Analysis Using Wireshark

### Objective

Capture and analyze TCP and UDP packets using Wireshark.

### Required Tools

- Kali Linux or Windows.
- Wireshark.
- Internet connection.
- Browser or terminal.

### Step 1 — Open Wireshark

1. Open Wireshark.
2. Select your active network interface.
3. Start packet capture.

### Step 2 — Generate TCP Traffic

Open a terminal and run:

```bash
curl -I https://example.com
```

This sends an HTTPS request.

### Step 3 — Apply TCP Filter

In Wireshark, enter:

```text
tcp
```

You can inspect:
- TCP source port.
- TCP destination port.
- SYN packets.
- ACK packets.
- FIN packets.
- TCP sequence numbers.

### Step 4 — Apply UDP Filter

Enter:

```text
udp
```

To generate DNS traffic, run:

```bash
nslookup example.com
```

Then inspect:
- UDP source port.
- UDP destination port.
- DNS query.
- DNS response.

### Step 5 — Filter Specific Traffic

TCP SYN packets:

```text
tcp.flags.syn == 1
```

TCP SYN packets without ACK:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

TCP FIN packets:

```text
tcp.flags.fin == 1
```

TCP RST packets:

```text
tcp.flags.reset == 1
```

DNS traffic:

```text
dns
```

HTTPS-related TCP traffic:

```text
tcp.port == 443
```

UDP port 53:

```text
udp.port == 53
```

**Note:** HTTPS over HTTP/3 may use UDP port 443 instead of TCP port 443.

---

# PART 6 — TCP and UDP Using Nmap

## 12. Port Scanning Basics

Nmap is a network scanning tool used to discover hosts, services and open ports.

Only scan systems you own or have explicit permission to test.

### TCP SYN Scan

```bash
nmap -sS 192.168.1.1
```

Purpose:
- Performs a TCP SYN scan.
- Identifies TCP port states.
- Commonly requires elevated privileges.

### TCP Connect Scan

```bash
nmap -sT 192.168.1.1
```

Purpose:
- Uses the operating system's connect() system call.
- Attempts to establish a full TCP connection.

### UDP Scan

```bash
sudo nmap -sU 192.168.1.1
```

Purpose:
- Scans UDP ports.
- Can be slower because UDP services may not respond.
- May report open|filtered when the result is inconclusive.

### Scan Specific Ports

```bash
nmap -p 22,53,80,443 192.168.1.1
```

### Important Port States

| State | Meaning |
|---|---|
| Open | An application is accepting connections or datagrams |
| Closed | Host is reachable, but no service is listening |
| Filtered | A firewall or network filter prevents a clear result |
| Open\|Filtered | Nmap cannot distinguish an open port from a filtered one |

---

# PART 7 — Cybersecurity Connection

## 13. TCP and UDP in Cybersecurity

Understanding TCP and UDP is important for network security and SOC analysis.

### TCP Security

- SYN flood attacks exploit TCP connection handling.
- Port scanning identifies exposed TCP services.
- TCP session analysis helps investigate suspicious connections.
- Firewall rules can restrict unwanted TCP traffic.

### UDP Security

- UDP can be abused in reflection and amplification attacks.
- DNS traffic can be analyzed for suspicious queries.
- Unnecessary UDP services can increase attack surface.
- Firewalls can restrict unauthorized UDP traffic.

### Security Best Practices

1. Close unnecessary ports.
2. Use firewalls to control inbound and outbound traffic.
3. Monitor unusual network connections.
4. Secure DNS services.
5. Disable unused network services.
6. Analyze suspicious packets using Wireshark.
7. Keep network services updated.

---

## 14. Key Takeaways

- TCP and UDP operate at Layer 4 of the OSI Model.
- TCP is connection-oriented.
- UDP is connectionless.
- TCP provides reliable, ordered byte-stream delivery.
- UDP provides low-overhead datagram delivery without built-in reliability.
- TCP uses a three-way handshake.
- UDP does not require a handshake.
- TCP header size is 20–60 bytes.
- UDP header size is 8 bytes.
- Wireshark helps analyze TCP and UDP traffic.
- Nmap helps identify TCP and UDP port states.

---

## 15. Learning Checklist

- [ ] Understand TCP and UDP.
- [ ] Learn TCP three-way handshake.
- [ ] Understand TCP termination.
- [ ] Learn TCP header fields.
- [ ] Learn UDP header fields.
- [ ] Compare TCP and UDP.
- [ ] Memorize important port numbers.
- [ ] Capture TCP traffic in Wireshark.
- [ ] Capture UDP and DNS traffic.
- [ ] Practice TCP and UDP scanning with Nmap on an authorized lab.

---

## Next Topic

**TCP Three-Way Handshake & TCP Connection Management — Deep Dive**

Learn SYN, SYN-ACK, ACK, sequence numbers, acknowledgments, retransmissions and TCP connection termination in detail.

---

**LEARN → PRACTICE → DOCUMENT → IMPROVE**

#Networking #TCP #UDP #Wireshark #Nmap #NetworkSecurity #CCNA #CyberSecurity #60DaysNetworkingJourney
