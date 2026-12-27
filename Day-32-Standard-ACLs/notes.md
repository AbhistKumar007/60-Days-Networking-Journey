
# Day 32 — Standard ACLs (Access Control Lists)

## 1. Introduction to ACLs

ACL stands for Access Control List.

An ACL is a set of rules configured on a router or Layer 3 device to permit or deny network traffic.

ACLs help network administrators control which traffic is allowed to pass through a network.

### Why do we use ACLs?

- Restrict access between networks.
- Allow or block specific source addresses.
- Control network traffic.
- Improve network security.
- Reduce unwanted traffic.
- Implement basic network access policies.

**Example:**

Suppose a company has two departments:

- HR Network: 192.168.10.0/24-
- IT Network: 192.168.20.0/24-

The administrator wants to prevent HR devices from accessing a particular network while allowing other traffic.

A Standard ACL can filter traffic based on the source IPv4 address.

---

## 2. Types of ACLs

There are two main types of IPv4 ACLs:

### A. Standard ACL

A Standard ACL filters traffic based only on the source IPv4 address.

It cannot filter based on:

- Destination IP address.
- TCP or UDP port number.
- Specific application protocol.

Example:

```bash
access-list 10 deny 192.168.10.10
access-list 10 permit any
```

This denies traffic from source IP 192.168.10.10 and permits traffic from other sources.

### B. Extended ACL

An Extended ACL can filter using:

- Source IP address
- Destination IP address
- Protocol (TCP, UDP, ICMP, etc.)
- Source port
- Destination port

Example:

```bash
access-list 100 deny tcp 192.168.10.10 0.0.0.0 192.168.20.10 0.0.0.0 eq 80
```

This denies TCP traffic from 192.168.10.10 to 192.168.20.10 with destination port 80.

We will study Extended ACLs in a separate lesson.

---

## 3. Standard ACL Number Range

Traditional numbered IPv4 Standard ACLs use:

**1–99 and 1300–1999**

Traditional numbered Extended ACLs use:

**100–199 and 2000–2699**

Standard ACLs can also be configured using named ACLs.

Example:

```bash
ip access-list standard BLOCK-HR
```

---

## 4. Standard ACL Syntax

Basic syntax:

```bash
access-list <ACL-number> <permit|deny> <source-address> <wildcard-mask>
```

Example:

```bash
access-list 10 deny 192.168.10.10 0.0.0.0
```

Explanation:

- `access-list` — Creates an ACL entry.
- `10` — ACL number.
- `deny` — Blocks matching traffic.
- `192.168.10.10` — Source IPv4 address.
- `0.0.0.0` — Matches the exact address.

### Important keywords

**permit:** Allows matching traffic.

**deny:** Blocks matching traffic.

**any:** Matches all IPv4 source addresses.

**host:** Matches one exact IPv4 address.

Examples:

```bash
access-list 10 deny host 192.168.10.10
access-list 10 permit any
```

The `host` keyword is equivalent to using a wildcard mask of `0.0.0.0`.

---

## 5. Understanding Wildcard Masks

A wildcard mask tells an ACL which bits of an IP address must match.

It is the inverse of a subnet mask.

### Example 1: Exact host

IP address: 192.168.10.10

Wildcard mask: 0.0.0.0

```bash
access-list 10 deny 192.168.10.10 0.0.0.0
```

This matches only 192.168.10.10.

### Example 2: Entire /24 network

Network: 192.168.10.0/24

Wildcard mask: 0.0.0.255

```bash
access-list 10 deny 192.168.10.0 0.0.0.255
```

This matches addresses in the 192.168.10.0/24 network.

### Common wildcard masks

| Subnet Prefix | Subnet Mask | Wildcard Mask |
|---|---|---|
| /8 | 255.0.0.0 | 0.255.255.255 |
| /16 | 255.255.0.0 | 0.0.255.255 |
| /24 | 255.255.255.0 | 0.0.0.255 |
| /25 | 255.255.255.128 | 0.0.0.127 |
| /26 | 255.255.255.192 | 0.0.0.63 |
| /27 | 255.255.255.224 | 0.0.0.31 |

**Formula:**

Wildcard Mask = 255.255.255.255 − Subnet Mask

---

## 6. Important ACL Rules

### Rule 1: ACLs are processed from top to bottom

The router checks ACL entries in order.

The first matching entry determines the action.

### Rule 2: Implicit Deny

Every ACL has an invisible rule at the end:

```bash
deny any
```

This means traffic not explicitly permitted is denied.

Example:

```bash
access-list 10 deny host 192.168.10.10
```

This ACL also blocks all other source addresses because there is no permit statement.

### Rule 3: Order matters

Incorrect order:

```bash
access-list 10 permit 192.168.10.0 0.0.0.255
access-list 10 deny host 192.168.10.10
```

The second entry will never block 192.168.10.10 because the first entry already permits it.

Correct order:

```bash
access-list 10 deny host 192.168.10.10
access-list 10 permit 192.168.10.0 0.0.0.255
```

### Rule 4: Standard ACL placement

A common design guideline is to place Standard ACLs close to the destination network.

Why?

Because Standard ACLs filter only by source IP. Placing them near the source could unintentionally block that source from reaching other networks.

However, the actual placement depends on the network policy and topology.

---

## 7. Applying an ACL to an Interface

Creating an ACL does not automatically activate it on an interface.

You must apply it to an interface.

Syntax:

```bash
interface <interface-name>
ip access-group <ACL-number> <in|out>
```

### Direction

**in:** Filters packets entering the router interface.

**out:** Filters packets leaving the router interface.

Example:

```bash
interface gigabitEthernet 0/0
ip access-group 10 out
```

This applies ACL 10 to traffic leaving G0/0.

---

# 8. Practical Lab — Standard ACL in Cisco Packet Tracer

## Objective

Create a Standard ACL that blocks one PC while allowing another PC to communicate with a remote network.

### Network Topology

Devices:

- 2 PCs
- 1 Switch
- 1 Router
- 1 Server

### IP Addressing Table

| Device | IP Address | Subnet Mask | Gateway |
|---|---|---|---|
| PC1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| Router G0/0 | 192.168.10.1 | 255.255.255.0 | — |
| Router G0/1 | 192.168.20.1 | 255.255.255.0 | — |
| Server | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |

### Step 1: Connect the devices

Connect:

- PC1 to Switch
- PC2 to Switch
- Switch to Router G0/0
- Router G0/1 to Server

### Step 2: Configure Router Interfaces

Open the router CLI.

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
```

### Step 3: Configure PC Addresses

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

Server:

```text
IP Address: 192.168.20.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.20.1
```

### Step 4: Test connectivity before ACL

From PC1:

```bash
ping 192.168.20.10
```

From PC2:

```bash
ping 192.168.20.10
```

Both PCs should be able to reach the server before applying the ACL.

### Step 5: Create Standard ACL

Requirement:

- Block PC1 (192.168.10.10).
- Allow PC2 (192.168.10.20).
- Allow other sources by policy.

Configure:

```bash
enable
configure terminal

access-list 10 deny host 192.168.10.10
access-list 10 permit any
```

Explanation:

- First rule blocks PC1.
- Second rule permits all other IPv4 sources.
- The explicit permit prevents the implicit deny from blocking all remaining traffic.

### Step 6: Apply ACL

The destination network is connected through G0/1.

Apply the ACL close to the destination:

```bash
interface gigabitEthernet 0/1
ip access-group 10 out
exit
```

### Step 7: Verify the ACL

From PC1:

```bash
ping 192.168.20.10
```

Expected: Traffic should be blocked by the ACL.

From PC2:

```bash
ping 192.168.20.10
```

Expected: Traffic should be permitted.

Note: The first ping may time out while ARP resolves. Repeat the test before concluding that the ACL is blocking traffic.

---

## 9. ACL Verification Commands

### Display all ACLs

```bash
show access-lists
```

### Display a specific ACL

```bash
show access-lists 10
```

### Display interface configuration

```bash
show ip interface gigabitEthernet 0/1
```

### Display running configuration

```bash
show running-config
```

### Display ACL counters

```bash
show access-lists
```

On supported platforms, match counters show how many packets matched each entry.

---

## 10. Removing or Modifying an ACL

### Remove ACL from an interface

```bash
configure terminal
interface gigabitEthernet 0/1
no ip access-group 10 out
```

### Delete the complete ACL

```bash
no access-list 10
```

Important: Removing the ACL from an interface and deleting the ACL are different operations.

Removing the ACL from an interface stops filtering there, but the ACL definition remains in the configuration.

---

## 11. Named Standard ACL

Instead of using a number, you can give an ACL a meaningful name.

Example:

```bash
configure terminal

ip access-list standard BLOCK-PC1
deny host 192.168.10.10
permit any
exit
```

Apply it:

```bash
interface gigabitEthernet 0/1
ip access-group BLOCK-PC1 out
```

Verify:

```bash
show access-lists
```

Named ACLs make configurations easier to understand and manage.

---

## 12. Standard ACL vs Extended ACL

| Feature | Standard ACL | Extended ACL |
|---|---|---|
| Source IP | Yes | Yes |
| Destination IP | No | Yes |
| Protocol filtering | No | Yes |
| TCP/UDP ports | No | Yes |
| Complexity | Basic | Advanced |
| Traditional numbered range | 1–99, 1300–1999 | 100–199, 2000–2699 |

---

## 13. Standard ACL and Cybersecurity

Standard ACLs are useful for basic network access control.

Cybersecurity applications:

1. Restricting access:
   - Block traffic from unwanted source IPv4 addresses.

2. Network segmentation:
   - Apply access policies between different network segments.

3. Traffic control:
   - Permit or deny traffic based on source address.

4. Security monitoring:
   - Check ACL match counters to understand which rules are being used.

5. Defense in depth:
   - Combine ACLs with firewalls, authentication, VLANs, and other security controls.

Important:
Standard ACLs are not a replacement for stateful firewalls or identity-based access control. They filter IPv4 traffic based on source addresses and do not authenticate the sender.

---

## 14. Common Mistakes

- Forgetting to apply the ACL to an interface.
- Applying the ACL in the wrong direction.
- Forgetting the implicit deny rule.
- Placing a broad permit rule before a specific deny rule.
- Using an incorrect wildcard mask.
- Applying a Standard ACL too close to the source without considering other destinations.
- Forgetting to configure the default gateway on PCs.
- Testing connectivity only once before ARP resolution completes.

---

## 15. Interview Questions

**Q1. What is an ACL?**

An Access Control List is a collection of rules used to permit or deny network traffic.

**Q2. What does a Standard ACL filter?**

It filters traffic based only on the source IPv4 address.

**Q3. What is the Standard ACL numbered range?**

1–99 and 1300–1999 for traditional numbered IPv4 Standard ACLs.

**Q4. What is an implicit deny?**

An invisible deny-all rule at the end of an ACL.

**Q5. What is a wildcard mask?**

A wildcard mask identifies which bits of an IP address must match during ACL evaluation.

**Q6. What is the difference between IN and OUT?**

IN filters packets entering an interface, while OUT filters packets leaving an interface.

**Q7. Where should a Standard ACL generally be placed?**

Close to the destination network, as it filters only on source IP addresses.

**Q8. Can a Standard ACL block HTTP traffic only?**

No. It cannot filter by TCP/UDP ports or application protocols.

**Q9. What is a named ACL?**

An ACL identified by a descriptive name instead of a number.

**Q10. Does creating an ACL automatically activate it?**

No. It must be applied to an interface using `ip access-group`.

---

## 16. Key Takeaways

- ACL stands for Access Control List.
- Standard ACLs filter using source IPv4 addresses only.
- ACLs process entries from top to bottom.
- First matching rule determines the action.
- Every ACL has an implicit deny at the end.
- Wildcard masks are used to match hosts and networks.
- ACLs must be applied to interfaces.
- IN and OUT determine the filtering direction.
- Standard ACLs are commonly placed close to the destination.
- Named ACLs make configurations easier to manage.

---

## 17. Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 Addressing
- Standard ACL Commands

---

## Learning Progress

**Day 32/60 — Standard ACLs**

LEARN → PRACTICE → DOCUMENT → IMPROVE

Next Topic: Extended ACLs — Advanced Traffic Filtering.
