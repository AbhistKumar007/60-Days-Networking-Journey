
# Day 33 — Extended ACLs (Advanced Traffic Filtering)

## 1. Introduction to Extended ACLs

ACL stands for Access Control List.

An Extended ACL is a set of rules used to permit or deny network traffic based on multiple parameters.

Unlike Standard ACLs, Extended ACLs can filter traffic using:

- Source IPv4 address
- Destination IPv4 address
- Protocol (TCP, UDP, ICMP, IP)
- Source port number
- Destination port number

### Why do we use Extended ACLs?

Imagine a company network:

- HR: 192.168.10.0/24
- IT: 192.168.20.0/24
- Server Network: 192.168.30.0/24

The company wants:

1. HR users to access the web server using HTTP.
2. HR users to be blocked from SSH access to the server.
3. IT users to access all required services.
4. Other traffic to follow a defined security policy.

A Standard ACL cannot distinguish HTTP from SSH traffic.

An Extended ACL can filter traffic based on protocol and destination port.

---

## 2. Standard ACL vs Extended ACL

| Feature | Standard ACL | Extended ACL |
|---|---|---|
| Source IP | Yes | Yes |
| Destination IP | No | Yes |
| Protocol | No | Yes |
| TCP filtering | No | Yes |
| UDP filtering | No | Yes |
| Port filtering | No | Yes |
| ICMP filtering | No | Yes |
| Filtering control | Basic | Advanced |

### Example

Standard ACL:

```bash
access-list 10 deny host 192.168.10.10
```

This denies traffic based on the source IP.

Extended ACL:

```bash
access-list 101 deny tcp host 192.168.10.10 host 192.168.30.10 eq 22
```

This denies TCP traffic from 192.168.10.10 to 192.168.30.10 when the destination port is 22 (SSH).

---

## 3. Extended ACL Number Range

Traditional numbered IPv4 Extended ACLs use:

- 100–199
- 2000–2699

Extended ACLs can also be created using descriptive names.

Example:

```bash
ip access-list extended BLOCK-SSH
```

---

## 4. Extended ACL Syntax

Basic syntax:

```bash
access-list <ACL-number> <permit|deny> <protocol> <source> <source-wildcard> <destination> <destination-wildcard> <operator> <port>
```

Example:

```bash
access-list 101 deny tcp host 192.168.10.10 host 192.168.30.10 eq 22
```

### Understanding each part

| Command Part | Meaning |
|---|---|
| access-list | Creates an ACL entry |
| 101 | Extended ACL number |
| deny | Blocks matching traffic |
| tcp | Matches TCP traffic |
| host 192.168.10.10 | Source IP |
| host 192.168.30.10 | Destination IP |
| eq 22 | Destination port 22 |

### Important keywords

| Keyword | Meaning |
|---|---|
| permit | Allow matching traffic |
| deny | Block matching traffic |
| tcp | Match TCP packets |
| udp | Match UDP packets |
| icmp | Match ICMP packets |
| ip | Match all IPv4 protocols |
| host | Match one exact IP |
| any | Match any IPv4 address |
| eq | Equal to a port number |
| neq | Not equal to a port number |
| gt | Greater than a port number |
| lt | Less than a port number |
| range | Match a range of ports |

---

## 5. Understanding Protocols and Port Numbers

Extended ACLs can control access to specific services.

| Service | Protocol | Port |
|---|---|---|
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| SSH | TCP | 22 |
| Telnet | TCP | 23 |
| FTP Control | TCP | 21 |
| SMTP | TCP | 25 |
| DNS | UDP/TCP | 53 |
| DHCP Server | UDP | 67 |
| DHCP Client | UDP | 68 |
| RDP | TCP/UDP | 3389 |
| SNMP | UDP | 161 |

Important:

- HTTP normally uses TCP port 80.
- HTTPS commonly uses TCP port 443.
- HTTP/3 uses QUIC over UDP, normally port 443.
- DNS can use both UDP and TCP port 53.

---

## 6. Wildcard Masks in Extended ACLs

Wildcard masks identify which bits of an IPv4 address must match.

Wildcard mask = 255.255.255.255 - Subnet Mask

Examples:

| Network | Subnet Mask | Wildcard Mask |
|---|---|---|
| 192.168.10.0/24 | 255.255.255.0 | 0.0.0.255 |
| 192.168.20.0/24 | 255.255.255.0 | 0.0.0.255 |
| 192.168.30.0/24 | 255.255.255.0 | 0.0.0.255 |
| Single Host | 255.255.255.255 | 0.0.0.0 |

### Example: Block SSH from one host

```bash
access-list 101 deny tcp host 192.168.10.10 host 192.168.30.10 eq 22
```

### Example: Block HTTP from an entire network

```bash
access-list 101 deny tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 80
```

---

## 7. Important ACL Rules

### Rule 1: Top-to-bottom processing

ACL entries are evaluated from top to bottom.

The first matching rule determines the action.

### Rule 2: Implicit Deny

Every ACL has an invisible rule at the end:

```bash
deny ip any any
```

This means all unmatched traffic is denied.

### Rule 3: Order matters

Incorrect configuration:

```bash
access-list 101 permit ip any any
access-list 101 deny tcp host 192.168.10.10 host 192.168.30.10 eq 22
```

The SSH deny rule will never be reached because the first rule permits all IPv4 traffic.

Correct configuration:

```bash
access-list 101 deny tcp host 192.168.10.10 host 192.168.30.10 eq 22
access-list 101 permit ip any any
```

### Rule 4: Extended ACL placement

A common design guideline is to place Extended ACLs close to the source network.

Why?

Extended ACLs can identify both source and destination, so unwanted traffic can often be stopped before it travels across the network.

Actual placement should still follow the intended network policy.

### Rule 5: ACLs are stateless

Traditional Cisco ACLs do not automatically track connection state.

For example, a TCP permit rule does not automatically create a stateful return-traffic allowance.

You may need additional rules for return traffic.

---

# 8. Practical Lab — Extended ACL in Cisco Packet Tracer

## Objective

Block SSH access from PC1 to a server while allowing HTTP access.

PC2 should be allowed to access both services.

### Network Topology

Devices:

- 2 PCs
- 1 Switch
- 1 Router
- 1 Server

### IP Addressing Table

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| Router G0/0 | 192.168.10.1 | 255.255.255.0 | — |
| Router G0/1 | 192.168.30.1 | 255.255.255.0 | — |
| Server | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |

### Step 1: Connect the devices

Connect:

- PC1 to Switch
- PC2 to Switch
- Switch to Router G0/0
- Router G0/1 to Server

### Step 2: Configure Router Interfaces

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.30.1 255.255.255.0
no shutdown
exit
```

### Step 3: Configure PC IP Addresses

PC1:

```text
IP Address: 192.168.10.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.10.1
```

PC2:

```text
IP Address: 192.168.10.20
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.10.1
```

### Step 4: Configure Server

Set:

```text
IP Address: 192.168.30.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.30.1
```

Open Server > Services.

Enable:

- HTTP: On
- SSH: On, if supported by your Packet Tracer server model

If SSH is not available on the Server model, use a supported SSH service device or verify the ACL using another supported TCP service on port 22.

### Step 5: Test connectivity before ACL

From PC1:

```bash
ping 192.168.30.10
```

From PC2:

```bash
ping 192.168.30.10
```

Both PCs should be able to reach the server before applying the ACL.

If using the Packet Tracer PC command prompt, use the browser to test HTTP:

```text
http://192.168.30.10
```

### Step 6: Create the Extended ACL

Requirement:

- Block SSH from PC1 to the server.
- Allow HTTP from PC1 to the server.
- Allow all IPv4 traffic from other sources, according to this lab's policy.

Configure:

```bash
enable
configure terminal

access-list 101 deny tcp host 192.168.10.10 host 192.168.30.10 eq 22

access-list 101 permit ip any any
```

Explanation:

- First command blocks TCP traffic from PC1 to the server on destination port 22.
- Second command permits all remaining IPv4 traffic.
- The explicit permit prevents the implicit deny from blocking other traffic.

### Step 7: Apply the ACL

Extended ACLs are commonly placed close to the source.

Apply ACL 101 inbound on G0/0:

```bash
interface gigabitEthernet 0/0
ip access-group 101 in
exit
```

This filters packets as they enter the router from the PC network.

### Step 8: Test the ACL

Expected results:

| Test | Expected Result |
|---|---|
| PC1 → Server HTTP | Allowed |
| PC1 → Server SSH | Blocked |
| PC1 → Server Ping | Allowed |
| PC2 → Server HTTP | Allowed |
| PC2 → Server SSH | Allowed |

Remember: The ACL blocks only the specified TCP destination port 22 traffic. It does not block ping or HTTP.

---

## 9. Verify Extended ACLs

### Display all ACLs

```bash
show access-lists
```

### Display a specific ACL

```bash
show access-lists 101
```

### Check interface ACL application

```bash
show ip interface gigabitEthernet 0/0
```

### Display running configuration

```bash
show running-config
```

### Check interface status

```bash
show ip interface brief
```

### Check ACL match counters

```bash
show access-lists
```

On supported devices, match counters help identify which ACL entries are being used.

---

## 10. Named Extended ACL

Named ACLs use descriptive names instead of numbers.

Example:

```bash
configure terminal

ip access-list extended BLOCK-SSH
deny tcp host 192.168.10.10 host 192.168.30.10 eq 22
permit ip any any
exit
```

Apply it:

```bash
interface gigabitEthernet 0/0
ip access-group BLOCK-SSH in
```

Verify:

```bash
show access-lists
```

---

## 11. Common Extended ACL Examples

### Block HTTP from a specific host

```bash
access-list 101 deny tcp host 192.168.10.10 any eq 80
```

### Block HTTPS from a specific host

```bash
access-list 101 deny tcp host 192.168.10.10 any eq 443
```

### Block ICMP ping from a specific host

```bash
access-list 101 deny icmp host 192.168.10.10 any echo
```

### Allow SSH to a specific server

```bash
access-list 101 permit tcp any host 192.168.30.10 eq 22
```

### Block DNS queries over UDP to a server

```bash
access-list 101 deny udp any host 192.168.30.10 eq 53
```

### Block an entire network from reaching another network

```bash
access-list 101 deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
```

### Permit all remaining IPv4 traffic

```bash
access-list 101 permit ip any any
```

---

## 12. Removing an Extended ACL

### Remove ACL from an interface

```bash
configure terminal
interface gigabitEthernet 0/0
no ip access-group 101 in
```

### Delete the ACL

```bash
no access-list 101
```

Important:

Removing an ACL from an interface does not delete its configuration.

Deleting an ACL removes the ACL definition.

---

## 13. Extended ACL and Cybersecurity

Extended ACLs are important for network security because they provide granular traffic control.

### Real-world applications

1. Block Unauthorized Services
   - Restrict SSH, Telnet, or other services where access is not required.

2. Protect Servers
   - Allow only required protocols and ports to reach server networks.

3. Network Segmentation
   - Control communication between departments and network segments.

4. Restrict ICMP Traffic
   - Control specific ICMP message types when required by policy.

5. Monitor Network Traffic
   - Use ACL counters and logs on supported platforms to investigate traffic patterns.

6. Reduce Attack Surface
   - Block unnecessary services and protocols.

Important:

ACLs are stateless packet filters. They are not a replacement for stateful firewalls, intrusion detection systems, or endpoint security.

---

## 14. Common Mistakes

- Using the wrong ACL number range.
- Forgetting the protocol field.
- Using an incorrect source or destination IP.
- Using an incorrect wildcard mask.
- Forgetting the destination port.
- Placing permit any before a specific deny rule.
- Forgetting the implicit deny rule.
- Applying the ACL to the wrong interface.
- Choosing the wrong direction (IN or OUT).
- Assuming ACLs automatically track return traffic.
- Testing an ACL before confirming basic network connectivity.

---

## 15. Interview Questions

**Q1. What is an Extended ACL?**

An Extended ACL filters IPv4 traffic based on source IP, destination IP, protocol, and TCP/UDP port numbers.

**Q2. What is the numbered range of Extended ACLs?**

100–199 and 2000–2699 for traditional numbered IPv4 Extended ACLs.

**Q3. What is the main difference between Standard and Extended ACLs?**

Standard ACLs filter using source IP addresses, while Extended ACLs can also filter using destination IP, protocol, and port numbers.

**Q4. What does the eq keyword mean?**

It matches an exact port number.

**Q5. What is the purpose of an Extended ACL?**

To control traffic more precisely between hosts, networks, and services.

**Q6. Where should Extended ACLs generally be placed?**

Close to the source network.

**Q7. What is the implicit deny rule?**

An automatic deny-all rule at the end of every ACL.

**Q8. Can an Extended ACL block HTTP but allow HTTPS?**

Yes. It can deny TCP destination port 80 and permit TCP destination port 443, provided the rules are ordered correctly.

**Q9. What is the difference between IN and OUT?**

IN filters traffic entering an interface, while OUT filters traffic leaving an interface.

**Q10. Are traditional ACLs stateful?**

No. Traditional ACLs do not automatically track connection states.

---

## 16. Key Takeaways

- Extended ACLs provide advanced IPv4 traffic filtering.
- They can filter source and destination IP addresses.
- They support TCP, UDP, ICMP, and other IP protocols.
- They can filter specific TCP/UDP ports.
- Traditional numbered Extended ACLs use ranges 100–199 and 2000–2699.
- ACLs are processed from top to bottom.
- The first matching rule determines the action.
- Every ACL has an implicit deny at the end.
- Extended ACLs are commonly placed close to the source.
- Correct interface placement and direction are essential.

---

## 17. Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 Networking
- TCP/UDP Protocols
- ACL Configuration

---

## Learning Progress

**Day 33/60 — Extended ACLs**

LEARN → PRACTICE → DOCUMENT → IMPROVE

Next Topic: Named ACLs and ACL Troubleshooting.
