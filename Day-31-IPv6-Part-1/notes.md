
# Day 31 — IPv6 Part 1: Fundamentals

## 1. Introduction to IPv6

IPv6 (Internet Protocol Version 6) is the latest version of the Internet Protocol used to identify devices and route packets across networks.

IPv6 was introduced mainly because the available IPv4 address space was becoming insufficient for the growing number of internet-connected devices.

### Why do we need IPv6?

IPv4 uses 32-bit addresses, providing approximately 4.3 billion possible addresses.

With smartphones, computers, servers, IoT devices, and cloud infrastructure increasing rapidly, IPv4 addresses became limited.

IPv6 solves this problem by using 128-bit addresses.

---

## 2. IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Address format | Decimal | Hexadecimal |
| Address example | 192.168.1.10 | 2001:db8::10 |
| Address space | 2³² | 2¹²⁸ |
| Header size | Variable (20–60 bytes) | Fixed (40 bytes) |
| Broadcast | Supported | Not supported |
| Multicast | Supported | Supported |
| Configuration | Manual / DHCP | SLAAC / DHCPv6 / Manual |
| ARP | Used | Replaced by Neighbor Discovery |
| Fragmentation | Routers and hosts | Source host only |

**Key point:** IPv6 provides an extremely large address space compared with IPv4.

---

## 3. IPv6 Address Structure

An IPv6 address contains 128 bits.

It is divided into 8 groups, with each group containing 16 bits.

Each group is written using hexadecimal digits and separated by colons.

Example:

2001:0DB8:0000:0000:0000:FF00:0042:8329

Each hexadecimal group contains four hexadecimal digits.

### Understanding hexadecimal

Hexadecimal uses 16 symbols:

0 1 2 3 4 5 6 7 8 9 A B C D E F

Each hexadecimal digit represents 4 bits.

Therefore:

- 1 hexadecimal digit = 4 bits
- 4 hexadecimal digits = 16 bits
- 8 groups × 16 bits = 128 bits

---

## 4. IPv6 Address Shortening

IPv6 addresses can be shortened using two rules.

### Rule 1: Remove leading zeros

Original:

2001:0DB8:0000:0000:0000:FF00:0042:8329

After removing leading zeros:

2001:DB8:0:0:0:FF00:42:8329

Important: Only leading zeros in a group can be removed.

### Rule 2: Replace consecutive zero groups with ::

Original:

2001:DB8:0:0:0:FF00:42:8329

Shortened:

2001:DB8::FF00:42:8329

Important rules:

- :: can replace one or more consecutive zero groups.
- :: can be used only once in an IPv6 address.
- Leading zeros can be removed from individual groups.

---

## 5. Types of IPv6 Addresses

IPv6 has three main address types.

### A. Unicast

A unicast address identifies a single network interface.

A packet sent to a unicast address is delivered to that interface.

Common unicast categories:

1. Global Unicast
   - Publicly routable IPv6 addresses.
   - Common range: 2000::/3.

2. Link-Local
   - Used for communication within the local network link.
   - Range: FE80::/10.
   - Automatically assigned to IPv6-enabled interfaces in normal configurations.
   - Routers do not forward link-local packets to other links.

3. Unique Local
   - Used for private internal communication.
   - Range: FC00::/7.
   - Commonly allocated from FD00::/8.

### B. Multicast

A multicast address identifies a group of interfaces.

A packet is delivered to members of that multicast group.

IPv6 multicast range:

FF00::/8

Examples:

- FF02::1 — All IPv6 nodes on the local link.
- FF02::2 — All IPv6 routers on the local link.

### C. Anycast

An anycast address is assigned to multiple interfaces.

A packet is delivered to one suitable interface, typically the nearest according to routing metrics.

Anycast uses unicast address space; it is not a separate address range.

**Important:** IPv6 does not use broadcast addresses. Multicast is used for many functions that used broadcast in IPv4.

---

## 6. Important IPv6 Address Ranges

| Address / Prefix | Purpose |
|---|---|
| 2000::/3 | Global Unicast |
| FE80::/10 | Link-Local |
| FC00::/7 | Unique Local |
| FF00::/8 | Multicast |
| ::1/128 | Loopback |
| ::/128 | Unspecified |
| 2001:DB8::/32 | Documentation and examples |

### Special addresses

- ::1 — IPv6 loopback address, similar to 127.0.0.1 in IPv4.
- :: — Unspecified address.
- 2001:DB8::/32 — Reserved for documentation and examples, not normal public deployment.

---

## 7. IPv6 Prefix Length

IPv6 uses prefix notation to identify the network portion of an address.

Example:

2001:DB8:1234:1::10/64

Here:

- 2001:DB8:1234:1 = Network prefix
- ::10 = Interface identifier portion
- /64 = First 64 bits represent the prefix

A /64 prefix is commonly used for IPv6 LAN subnets.

Unlike IPv4, IPv6 does not use a dotted-decimal subnet mask.

---

## 8. IPv6 Configuration Basics

IPv6 can be configured using:

1. Static configuration
2. SLAAC (Stateless Address Autoconfiguration)
3. DHCPv6

### SLAAC

SLAAC allows a device to configure its own IPv6 address using information advertised by a router.

It uses Router Advertisement (RA) messages.

### DHCPv6

DHCPv6 can provide IPv6 configuration information to devices.

It supports stateful and stateless operation.

---

## 9. Basic IPv6 Commands

### Windows

Display IPv6 configuration:

```bash
ipconfig
```

Display detailed network information:

```bash
ipconfig /all
```

Test IPv6 connectivity to loopback:

```bash
ping ::1
```

Display IPv6 routing table:

```bash
route print -6
```

### Kali Linux

Display IPv6 addresses:

```bash
ip -6 addr
```

Display IPv6 routes:

```bash
ip -6 route
```

Test IPv6 loopback:

```bash
ping -6 ::1
```

Display IPv6 neighbor information:

```bash
ip -6 neigh
```

---

## 10. Practical Lab — Explore IPv6 on Kali Linux

### Objective

Inspect IPv6 addresses and routes on your Kali Linux machine.

### Step 1: Check IPv6 addresses

```bash
ip -6 addr
```

Look for:

- `::1` — Loopback address.
- `fe80::` — Link-local address.
- `scope global` — Globally scoped address, if assigned.

### Step 2: Check IPv6 routes

```bash
ip -6 route
```

Observe:

- Default IPv6 route, if available.
- Interface names.
- Connected IPv6 network prefixes.

### Step 3: Test loopback connectivity

```bash
ping -6 ::1
```

Expected result: Successful replies from the local IPv6 loopback interface.

### Step 4: Check IPv6 neighbors

```bash
ip -6 neigh
```

This displays IPv6 neighbor information maintained by the system.

Note: The neighbor table may be empty if no neighbor discovery has occurred.

### Step 5: Check IPv6 configuration on Windows

Open Command Prompt:

```bash
ipconfig /all
```

Observe the IPv6 addresses assigned to your Windows network adapter.

---

## 11. IPv6 and Cybersecurity

IPv6 is important in network security because:

1. Attack Surface:
   - IPv6 may be enabled even when an administrator primarily uses IPv4.
   - Unmonitored IPv6 traffic can create visibility gaps.

2. Neighbor Discovery:
   - IPv6 uses Neighbor Discovery Protocol (NDP) instead of ARP.
   - NDP security and monitoring are important.

3. Firewall Configuration:
   - IPv6 firewall rules must be configured separately where required.
   - Do not assume IPv4 firewall policies automatically protect IPv6 traffic.

4. Network Monitoring:
   - Security analysts should monitor both IPv4 and IPv6 traffic.
   - Wireshark supports IPv6 packet analysis.

5. Rogue Router Advertisements:
   - Unauthorized Router Advertisement messages can affect network configuration.
   - Network protections such as RA Guard can help on supported switches.

---

## 12. Important Interview Questions

**Q1. What is IPv6?**

IPv6 is a 128-bit Internet Protocol designed to provide a much larger address space than IPv4.

**Q2. How many bits are in IPv6?**

128 bits.

**Q3. Why was IPv6 introduced?**

Mainly to address IPv4 address exhaustion and support the growing number of connected devices.

**Q4. Does IPv6 support broadcast?**

No. IPv6 uses multicast for many functions.

**Q5. What is the IPv6 loopback address?**

::1

**Q6. What is the IPv6 link-local range?**

FE80::/10

**Q7. What is SLAAC?**

Stateless Address Autoconfiguration allows devices to configure their IPv6 addresses using router advertisements.

**Q8. What is the difference between unicast and multicast?**

Unicast communicates with one interface, while multicast communicates with a group of interfaces.

**Q9. What is the common IPv6 LAN prefix length?**

/64.

**Q10. Which protocol replaces ARP in IPv6?**

Neighbor Discovery Protocol (NDP), which uses ICMPv6.

---

## 13. Key Takeaways

- IPv6 uses 128-bit addresses.
- IPv6 addresses are written in hexadecimal.
- An IPv6 address contains 8 groups of 16 bits.
- Leading zeros can be removed.
- Consecutive zero groups can be compressed using `::` once.
- IPv6 supports Unicast, Multicast, and Anycast.
- IPv6 does not use broadcast.
- `::1` is the loopback address.
- `FE80::/10` is the link-local range.
- SLAAC enables automatic IPv6 address configuration.
- IPv6 security and monitoring are essential for network security professionals.

---

## 14. Tools Used

- Kali Linux
- Windows Command Prompt
- Linux Terminal
- Wireshark (for upcoming packet analysis)

---

## 15. Learning Progress

**Day 31/60 — IPv6 Part 1: Fundamentals**

LEARN → PRACTICE → DOCUMENT → IMPROVE

Next Topic: IPv6 Part 2 — Address Configuration and Practical Implementation.
