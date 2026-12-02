
# Day 26 — Dynamic Routing

## 1. Introduction to Dynamic Routing

Dynamic Routing is a networking process in which routers automatically learn and exchange routing information with other routers.

Instead of manually configuring every route, routers use routing protocols to discover available networks and select the best paths.

### Why Do We Need Dynamic Routing?

Imagine a network with 5 routers.

With static routing:
- Routes must be configured manually.
- Network changes require manual updates.
- Managing large networks becomes difficult.

With dynamic routing:
- Routers exchange routing information automatically.
- Routes can update when network topology changes.
- Network management becomes easier.
- Routing can adapt to link failures.

**Example:** If one network path goes down, a dynamic routing protocol can select another available path if one exists.

---

## 2. How Dynamic Routing Works

1. Routers discover neighboring routers.
2. They exchange routing information.
3. They learn remote networks.
4. They calculate the best available route.
5. They add selected routes to the routing table.
6. They update routes when network topology changes.

### Basic Flowchart

```text
     Router Starts
           |
           v
  Discover Neighbors
           |
           v
 Exchange Route Information
           |
           v
  Calculate Best Path
           |
           v
   Update Routing Table
           |
           v
   Forward Data Packets
           |
           v
  Detect Network Changes
           |
           v
     Recalculate Routes
```

---

## 3. Types of Dynamic Routing Protocols

Dynamic routing protocols are mainly classified into three categories.

### A. Distance Vector Routing

Distance Vector protocols select routes using distance and direction information.

- Routers share routing information with neighbors.
- They use metrics such as hop count.
- Routing updates are exchanged periodically or when changes occur, depending on the protocol.

**Example:** RIP (Routing Information Protocol).

### B. Link State Routing

Link State protocols build a map of the network topology.

- Routers share link-state information.
- They calculate the shortest paths.
- They use algorithms such as Dijkstra's Shortest Path First (SPF).

**Examples:** OSPF and IS-IS.

### C. Path Vector Routing

Path Vector protocols use path information to select routes between autonomous systems.

- They maintain information about the path to a destination.
- They support policy-based routing decisions.
- They are commonly used for Internet routing.

**Example:** BGP (Border Gateway Protocol).

---

## 4. Important Dynamic Routing Protocols

| Protocol | Type | Main Feature |
|---|---|---|
| RIP | Distance Vector | Uses hop count |
| OSPF | Link State | Uses cost |
| EIGRP | Advanced Distance Vector | Uses composite metric |
| IS-IS | Link State | Uses SPF algorithm |
| BGP | Path Vector | Uses AS path and routing policies |

### RIP (Routing Information Protocol)

- Uses hop count as its routing metric.
- Maximum usable hop count is 15.
- 16 hops represents an unreachable destination.
- Uses UDP port 520 for RIP v2.
- Suitable for small networks and learning labs.

### OSPF (Open Shortest Path First)

- Uses Link State routing.
- Calculates paths using the SPF algorithm.
- Uses cost as its metric.
- Supports hierarchical network design using areas.
- Uses IP protocol number 89, not a TCP or UDP port.

### EIGRP (Enhanced Interior Gateway Routing Protocol)

- Advanced Distance Vector routing protocol.
- Uses the DUAL algorithm.
- Uses a composite metric.
- Commonly associated with Cisco networks.
- Supports fast convergence.

### BGP (Border Gateway Protocol)

- Path Vector routing protocol.
- Used to exchange routes between Autonomous Systems.
- Plays a major role in Internet routing.
- Uses TCP port 179.

---

## 5. Static Routing vs Dynamic Routing

| Static Routing | Dynamic Routing |
|---|---|
| Manually configured | Learned automatically |
| No routing protocol required | Uses routing protocols |
| Suitable for small/simple networks | Suitable for larger networks |
| Manual updates needed | Can adapt to topology changes |
| Low protocol overhead | Uses CPU, memory and bandwidth |
| Predictable configuration | More complex configuration |

**Important:** Dynamic routing is not always better. Static routes are still useful for small networks, default routes and specific network designs.

---

## 6. Important Routing Terms

### Routing Table

A routing table stores information about available network destinations and the paths used to reach them.

Command:

```bash
show ip route
```

### Metric

A metric is a value used by a routing protocol to select the preferred route.

Examples:
- RIP: Hop Count
- OSPF: Cost
- EIGRP: Composite Metric

### Convergence

Convergence is the process through which routers reach a consistent view of the network after a topology change.

### Next Hop

The next-hop IP address is the address of the next router used to reach a destination network.

### Administrative Distance (AD)

Administrative Distance indicates the trustworthiness of a route source when multiple routing sources provide a route to the same destination.

Lower AD is preferred.

Common Cisco defaults:

| Route Source | AD |
|---|---:|
| Connected | 0 |
| Static | 1 |
| EIGRP Internal | 90 |
| OSPF | 110 |
| RIP | 120 |

---

## 7. Practical Lab — Introduction to Dynamic Routing

### Objective

Connect three routers using a dynamic routing protocol and allow their LAN networks to communicate.

### Required Devices

- 3 Cisco Routers.
- 3 Switches.
- 3 PCs.
- Copper Ethernet cables.
- Cisco Packet Tracer.

### Network Topology

```text
 PC1                 PC2                 PC3
  |                   |                   |
 SW1                 SW2                 SW3
  |                   |                   |
 R1 ---------------- R2 ---------------- R3
       WAN Link 1          WAN Link 2
```

### IP Addressing Plan

| Device/Interface | IP Address | Subnet Mask |
|---|---|---|
| R1 G0/0 | 192.168.1.1 | 255.255.255.0 |
| R1 G0/1 | 10.0.12.1 | 255.255.255.252 |
| R2 G0/0 | 192.168.2.1 | 255.255.255.0 |
| R2 G0/1 | 10.0.12.2 | 255.255.255.252 |
| R2 G0/2 | 10.0.23.1 | 255.255.255.252 |
| R3 G0/0 | 192.168.3.1 | 255.255.255.0 |
| R3 G0/1 | 10.0.23.2 | 255.255.255.252 |

PC Configuration:

| PC | IP Address | Default Gateway |
|---|---|---|
| PC1 | 192.168.1.10/24 | 192.168.1.1 |
| PC2 | 192.168.2.10/24 | 192.168.2.1 |
| PC3 | 192.168.3.10/24 | 192.168.3.1 |

**Note:** Use router models and interface names that support the connections shown. If your router has different interfaces, adjust the commands accordingly.

---

## 8. Configure IP Addresses

### Router 1

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.12.1 255.255.255.252
no shutdown
exit

end
```

### Router 2

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.12.2 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/2
ip address 10.0.23.1 255.255.255.252
no shutdown
exit

end
```

### Router 3

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.3.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.23.2 255.255.255.252
no shutdown
exit

end
```

---

## 9. Configure RIP Version 2

For this beginner lab, we will use RIPv2.

### Router 1

```bash
enable
configure terminal

router rip
version 2
no auto-summary
network 192.168.1.0
network 10.0.0.0

end
```

### Router 2

```bash
enable
configure terminal

router rip
version 2
no auto-summary
network 192.168.2.0
network 10.0.0.0

end
```

### Router 3

```bash
enable
configure terminal

router rip
version 2
no auto-summary
network 192.168.3.0
network 10.0.0.0

end
```

**Note:** On Cisco IOS RIP, the `network` command enables RIP on matching interfaces. The `10.0.0.0` statement covers the 10.0.12.0/30 and 10.0.23.0/30 links.

---

## 10. Verify Dynamic Routing

### Check Routing Table

```bash
show ip route
```

Important route codes:

| Code | Meaning |
|---|---|
| C | Connected |
| L | Local |
| R | RIP |
| S | Static |
| O | OSPF |
| D | EIGRP |

You should see remote LAN routes marked with `R` after RIP converges.

### Check RIP Information

```bash
show ip protocols
```

Displays:
- Active routing protocol.
- Advertised networks.
- Routing update information.
- Routing timers.

### Check Interface Status

```bash
show ip interface brief
```

### Test Connectivity

From PC1:

```bash
ping 192.168.2.10
ping 192.168.3.10
```

Successful replies indicate that communication is working between the LANs.

---

## 11. Common Troubleshooting

| Problem | Possible Solution |
|---|---|
| Interface down | Check cable and `no shutdown` |
| No RIP routes | Check RIP configuration |
| Incorrect IP address | Verify IP and subnet mask |
| Ping fails | Check PC default gateway |
| Missing network | Verify RIP `network` statements |
| Routes not updating | Check neighbor connectivity and RIP status |

Useful commands:

```bash
show ip route
show ip protocols
show ip interface brief
show running-config
```

---

## 12. Dynamic Routing and Cybersecurity

Dynamic routing is important for network security and infrastructure reliability.

Security considerations:

1. Use routing authentication where supported.
2. Restrict routing protocol updates to trusted interfaces.
3. Use passive interfaces on LAN-facing ports when appropriate.
4. Monitor unexpected routing changes.
5. Protect router management access.
6. Use ACLs and firewall policies to control traffic.

**Important:** Dynamic routing provides path discovery, not traffic security. Use authentication and network security controls to protect routing infrastructure.

---

## 13. Key Takeaways

- Dynamic routing automatically learns network routes.
- Routers exchange routing information using protocols.
- RIP is a Distance Vector protocol.
- OSPF is a Link State protocol.
- EIGRP uses the DUAL algorithm.
- BGP is a Path Vector protocol.
- Metrics help select preferred routes.
- Convergence helps routers adapt to network changes.
- `show ip route` verifies learned routes.

---

## 14. Learning Progress

- [x] Understand Static Routing.
- [x] Learn Dynamic Routing fundamentals.
- [x] Understand routing protocol types.
- [x] Compare RIP, OSPF, EIGRP and BGP.
- [ ] Configure RIPv2 in Packet Tracer.
- [ ] Verify dynamically learned routes.
- [ ] Practice routing troubleshooting.

---

## Next Topic

**RIP (Routing Information Protocol) — Deep Dive**

Learn RIP versions, hop count, timers, limitations and practical configuration.

---

**LEARN → PRACTICE → DOCUMENT → IMPROVE**

#Networking #DynamicRouting #RIP #CiscoPacketTracer #CCNA #NetworkSecurity #CyberSecurity #60DaysNetworkingJourney
