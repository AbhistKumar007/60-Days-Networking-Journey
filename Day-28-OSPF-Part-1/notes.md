
# Day 28 — OSPF Part 1 (Open Shortest Path First)

## 1. Introduction to OSPF

OSPF stands for Open Shortest Path First.

It is a Link-State Dynamic Routing Protocol used by routers to discover networks, exchange routing information and calculate the shortest available paths.

OSPF uses the Shortest Path First (SPF) algorithm, also known as Dijkstra's algorithm.

### Why Do We Need OSPF?

In large networks, manually configuring routes becomes difficult.

OSPF helps by:
- Automatically learning remote networks.
- Calculating the best available paths.
- Adapting to network topology changes.
- Supporting large enterprise networks.
- Organizing networks into areas.

**Example:** If one network link fails, OSPF can calculate an alternative path when one is available.

---

## 2. Important Features of OSPF

| Feature | Description |
|---|---|
| Routing Type | Link State |
| Algorithm | Dijkstra's SPF |
| Metric | Cost |
| Administrative Distance | 110 (Cisco default) |
| Protocol Number | 89 |
| Multicast Address | 224.0.0.5 and 224.0.0.6 |
| Transport | Directly over IP, not TCP/UDP |
| Convergence | Generally fast |
| VLSM Support | Yes |
| CIDR Support | Yes |

### Important Points

- OSPF is an open standard routing protocol.
- It uses cost to select the best route.
- It supports hierarchical network design.
- It exchanges Link-State Advertisements (LSAs).
- It builds a Link-State Database (LSDB).

---

## 3. How OSPF Works

OSPF follows a systematic process to establish routing information.

### Working Process

1. Routers send Hello packets.
2. Neighbor relationships are established.
3. Routers exchange database information.
4. Link-State Advertisements are shared.
5. Routers build a Link-State Database.
6. SPF calculates the shortest paths.
7. Best routes are installed in the routing table.

### OSPF Flowchart

```text
       Router Starts
             |
             v
       Send Hello Packets
             |
             v
     Discover OSPF Neighbors
             |
             v
     Exchange Database Info
             |
             v
      Build Link-State DB
             |
             v
      Run SPF Algorithm
             |
             v
      Select Best Routes
             |
             v
      Update Routing Table
```

---

## 4. OSPF Important Terminology

### A. Router ID (RID)

A Router ID is a unique 32-bit identifier used to identify an OSPF router.

It is written in IPv4 address format.

Example:

```text
1.1.1.1
2.2.2.2
3.3.3.3
```

Router ID selection:
- Manually configured Router ID has priority.
- Otherwise, the highest IP address on an active loopback interface is selected.
- If no loopback exists, the highest IP address on an eligible active physical interface is selected.

**Best Practice:** Configure Router IDs manually for predictable network operation.

### B. Area

An OSPF Area is a logical grouping of routers and networks that helps organize routing information.

- Area 0 is called the Backbone Area.
- Other areas connect to Area 0 through appropriate OSPF design.
- Areas help reduce routing overhead in larger networks.

### C. Cost

Cost is the metric OSPF uses to select the best path.

Cisco's default reference bandwidth is commonly 100 Mbps.

Basic formula:

```text
Cost = Reference Bandwidth / Interface Bandwidth
```

Example:

| Bandwidth | Default Cost |
|---|---:|
| 10 Mbps | 10 |
| 100 Mbps | 1 |
| 1 Gbps | 1 |
| 10 Gbps | 1 |

**Important:** With Cisco's traditional default reference bandwidth of 100 Mbps, faster interfaces can all have a cost of 1. In real networks, configure a suitable reference bandwidth consistently across routers.

### D. Neighbor

An OSPF Neighbor is another router discovered through OSPF Hello packets.

### E. LSDB

LSDB stands for Link-State Database.

It stores information about the OSPF topology within an area.

### F. LSA

LSA stands for Link-State Advertisement.

LSAs carry information about routers, links and network topology.

---

## 5. OSPF Router Types

| Router Type | Purpose |
|---|---|
| Internal Router | All OSPF interfaces belong to the same area |
| Backbone Router | Has an interface in Area 0 |
| ABR | Connects multiple OSPF areas |
| ASBR | Connects OSPF to another routing domain |

### Important

- ABR = Area Border Router.
- ASBR = Autonomous System Boundary Router.
- Area 0 is the OSPF backbone.

---

## 6. OSPF Packet Types

OSPF uses five main packet types.

| Packet | Purpose |
|---|---|
| Hello | Discovers and maintains neighbors |
| DBD | Database Description |
| LSR | Link-State Request |
| LSU | Link-State Update |
| LSAck | Link-State Acknowledgment |

### Easy Way to Remember

```text
Hello → Discover Neighbors
DBD   → Describe Database
LSR   → Request Information
LSU   → Send Updates
LSAck → Acknowledge Updates
```

---

# PART 2 — OSPF Configuration

## 7. Practical Lab — Single Area OSPF

### Objective

Configure OSPF between two routers and allow their LAN networks to communicate.

### Required Devices

- 2 Cisco Routers.
- 2 Switches.
- 2 PCs.
- Cisco Packet Tracer.
- Ethernet cables.

### Network Topology

```text
 PC1                         PC2
  |                           |
 SW1                         SW2
  |                           |
 R1 ------------------------- R2
       10.0.12.0/30
```

### IP Addressing Table

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0 | 192.168.1.1/24 |
| R1 | G0/1 | 10.0.12.1/30 |
| R2 | G0/0 | 192.168.2.1/24 |
| R2 | G0/1 | 10.0.12.2/30 |

### PC Configuration

| PC | IP Address | Default Gateway |
|---|---|---|
| PC1 | 192.168.1.10/24 | 192.168.1.1 |
| PC2 | 192.168.2.10/24 | 192.168.2.1 |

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

end
```

---

## 9. Configure OSPF on Router 1

```bash
enable
configure terminal

router ospf 1
router-id 1.1.1.1
network 192.168.1.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0

end
```

### Command Explanation

| Command | Purpose |
|---|---|
| `router ospf 1` | Starts OSPF process 1 |
| `router-id 1.1.1.1` | Sets Router ID |
| `network` | Selects interfaces for OSPF |
| `0.0.0.255` | Wildcard mask |
| `area 0` | Places matching interfaces in Area 0 |

---

## 10. Configure OSPF on Router 2

```bash
enable
configure terminal

router ospf 1
router-id 2.2.2.2
network 192.168.2.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0

end
```

**Important:** Both routers must have compatible OSPF settings on their shared link, including matching area IDs, subnet connectivity and Hello/Dead timers.

---

## 11. Verify OSPF Configuration

### Check OSPF Neighbors

```bash
show ip ospf neighbor
```

Displays neighboring OSPF routers and their adjacency state.

### Check Routing Table

```bash
show ip route
```

Look for the letter `O`.

Example:

```text
O 192.168.2.0/24 [110/...] via 10.0.12.2
```

Meaning:
- O = OSPF route.
- 110 = Default OSPF administrative distance.
- Next value = OSPF route metric.
- 10.0.12.2 = Next-hop address.

### Check OSPF Interface Details

```bash
show ip ospf interface brief
```

### Check OSPF Process

```bash
show ip protocols
```

### Check Link-State Database

```bash
show ip ospf database
```

---

## 12. Test Connectivity

From PC1:

```bash
ping 192.168.2.10
```

If configured correctly, PC1 should receive replies from PC2.

You can also test the route:

```bash
tracert 192.168.2.10
```

On a Cisco router, use:

```bash
traceroute 192.168.2.10
```

---

## 13. Common OSPF Troubleshooting

| Problem | Possible Solution |
|---|---|
| Neighbor not forming | Check IP connectivity and OSPF configuration |
| Area mismatch | Configure matching area IDs on shared link |
| Wrong Router ID | Configure unique Router IDs |
| Missing routes | Check network statements and LSDB |
| Interface down | Check cable and `no shutdown` |
| Authentication mismatch | Verify authentication settings |
| Hello/Dead timer mismatch | Check OSPF interface timers |

Useful commands:

```bash
show ip ospf neighbor
show ip ospf interface
show ip ospf database
show ip route
show ip protocols
show running-config
```

---

## 14. OSPF and Network Security

OSPF is important in enterprise network infrastructure.

Security best practices:

1. Use OSPF authentication where supported.
2. Configure passive interfaces on LAN-facing ports where appropriate.
3. Allow OSPF communication only with trusted routers.
4. Monitor unexpected neighbor relationships.
5. Use ACLs carefully to protect routing infrastructure.
6. Use unique Router IDs.
7. Keep router software and configurations updated.

**Important:** OSPF is a routing protocol, not an encryption protocol. Authentication helps protect routing exchanges but does not encrypt user traffic.

---

## 15. Key Takeaways

- OSPF is a Link-State routing protocol.
- It uses Dijkstra's SPF algorithm.
- OSPF uses cost as its routing metric.
- Area 0 is the Backbone Area.
- Router ID uniquely identifies an OSPF router.
- LSAs share topology information.
- LSDB stores topology information.
- OSPF uses five packet types.
- OSPF uses IP protocol number 89.
- OSPF routes appear with `O` in the routing table.
- Default Cisco OSPF administrative distance is 110.

---

## 16. Learning Checklist

- [ ] Understand OSPF fundamentals.
- [ ] Learn OSPF Router ID.
- [ ] Understand Areas and Area 0.
- [ ] Learn OSPF cost.
- [ ] Understand LSAs and LSDB.
- [ ] Learn five OSPF packet types.
- [ ] Configure single-area OSPF.
- [ ] Verify OSPF neighbors.
- [ ] Test connectivity between LANs.

---

## Next Topic

**OSPF Part 2 — DR/BDR Election, OSPF States & Multi-Router Configuration**

Learn how OSPF elects Designated Routers, establishes adjacencies and handles larger network topologies.

---

**LEARN → PRACTICE → DOCUMENT → IMPROVE**

#Networking #OSPF #DynamicRouting #CiscoPacketTracer #CCNA #NetworkSecurity #CyberSecurity #60DaysNetworkingJourney
