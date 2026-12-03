
# Day 27 — RIP & EIGRP (Dynamic Routing)

## 1. Introduction

RIP and EIGRP are dynamic routing protocols used by routers to learn routes, exchange network information and select paths to destination networks.

Instead of manually configuring every route, routers use these protocols to share routing information automatically.

Today's topics:
- RIP (Routing Information Protocol)
- EIGRP (Enhanced Interior Gateway Routing Protocol)
- Routing metrics
- Configuration and verification
- RIP vs EIGRP comparison

---

# PART 1 — RIP (Routing Information Protocol)

## 2. What is RIP?

RIP is a Distance Vector dynamic routing protocol that selects routes based on the number of routers (hops) a packet must cross to reach its destination.

### Important Features

- Type: Distance Vector
- Metric: Hop Count
- Maximum usable hop count: 15
- Hop count 16: Unreachable
- RIP uses UDP port 520.
- RIP periodically exchanges routing updates.
- Suitable for small networks.

### How RIP Works

1. Router discovers directly connected networks.
2. It exchanges routing information with neighboring routers.
3. It learns remote networks.
4. It calculates the route using hop count.
5. It updates its routing table.

### RIP Versions

| Feature | RIPv1 | RIPv2 |
|---|---|---|
| Classful/Classless | Classful | Classless |
| VLSM Support | No | Yes |
| CIDR Support | No | Yes |
| Authentication | No | Supports authentication |
| Updates | Broadcast | Multicast |
| Multicast Address | Not applicable | 224.0.0.9 |

**Important:** RIPv2 uses multicast address 224.0.0.9 and supports VLSM and CIDR.

## 3. RIP Configuration

### Network Topology

```text
 PC1                 PC2
  |                   |
 R1 ---------------- R2
       10.0.12.0/30
```

### IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0 | 192.168.1.1/24 |
| R1 | G0/1 | 10.0.12.1/30 |
| R2 | G0/0 | 192.168.2.1/24 |
| R2 | G0/1 | 10.0.12.2/30 |

PC Configuration:

| PC | IP Address | Default Gateway |
|---|---|---|
| PC1 | 192.168.1.10/24 | 192.168.1.1 |
| PC2 | 192.168.2.10/24 | 192.168.2.1 |

### Step 1 — Configure R1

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

router rip
version 2
no auto-summary
network 192.168.1.0
network 10.0.0.0

end
```

### Step 2 — Configure R2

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

router rip
version 2
no auto-summary
network 192.168.2.0
network 10.0.0.0

end
```

### Step 3 — Verify RIP

```bash
show ip route
show ip protocols
show ip rip database
```

Look for the letter `R` in the routing table.

Example:

```text
R 192.168.2.0/24 [120/1] via 10.0.12.2
```

Meaning:
- R = RIP route
- 120 = RIP administrative distance
- 1 = Hop count
- 10.0.12.2 = Next-hop router

### Step 4 — Test Connectivity

From PC1:

```bash
ping 192.168.2.10
```

Successful replies indicate that both LANs can communicate.

---

# PART 2 — EIGRP (Enhanced Interior Gateway Routing Protocol)

## 4. What is EIGRP?

EIGRP is an advanced distance-vector routing protocol that uses the Diffusing Update Algorithm (DUAL) to calculate loop-free routes and select efficient paths.

It is commonly associated with Cisco networking environments.

### Important Features

- Type: Advanced Distance Vector
- Algorithm: DUAL
- Metric: Composite metric
- Uses bandwidth and delay by default.
- Supports unequal-cost load balancing.
- Supports fast convergence.
- Supports route summarization.

### How EIGRP Works

1. Routers discover neighbors using Hello packets.
2. They establish neighbor relationships.
3. They exchange routing information.
4. DUAL calculates loop-free paths.
5. The best route is selected.
6. Routing information is updated when changes occur.

### Important EIGRP Terms

| Term | Meaning |
|---|---|
| Neighbor | Router connected through an EIGRP-enabled network |
| DUAL | Algorithm used to calculate loop-free routes |
| Successor | Best route to a destination |
| Feasible Successor | Backup route satisfying the feasibility condition |
| Feasible Distance | Best known total metric to a destination |
| Reported Distance | Neighbor's advertised distance to a destination |

**Remember:** A feasible successor can provide a backup path without waiting for a full route recalculation.

## 5. EIGRP Configuration

We will use the same two-router topology from the RIP lab.

### Step 1 — Configure EIGRP on R1

```bash
enable
configure terminal

router eigrp 100
network 192.168.1.0 0.0.0.255
network 10.0.12.0 0.0.0.3
no auto-summary

end
```

### Step 2 — Configure EIGRP on R2

```bash
enable
configure terminal

router eigrp 100
network 192.168.2.0 0.0.0.255
network 10.0.12.0 0.0.0.3
no auto-summary

end
```

**Important:**
- `100` is the EIGRP Autonomous System (AS) number.
- Both routers must use the same AS number to become EIGRP neighbors.
- The wildcard mask identifies the matching network addresses.
- `no auto-summary` disables automatic classful route summarization on platforms supporting this command.

### Step 3 — Verify EIGRP

```bash
show ip route
show ip eigrp neighbors
show ip eigrp topology
show ip protocols
```

Look for the letter `D` in the routing table.

Example:

```text
D 192.168.2.0/24 [90/...] via 10.0.12.2
```

Meaning:
- D = EIGRP route
- 90 = Default internal EIGRP administrative distance
- The next number is the EIGRP metric
- 10.0.12.2 = Next-hop router

### Step 4 — Test Connectivity

From PC1:

```bash
ping 192.168.2.10
```

If the configuration is correct, PC1 should communicate with PC2.

---

# PART 3 — RIP vs EIGRP

## 6. Comparison Table

| Feature | RIP | EIGRP |
|---|---|---|
| Routing Type | Distance Vector | Advanced Distance Vector |
| Algorithm | Bellman-Ford based | DUAL |
| Metric | Hop Count | Composite Metric |
| Maximum Hops | 15 usable | Configurable limit |
| Convergence | Generally slower | Generally faster |
| Updates | Periodic | Mostly triggered/incremental |
| Load Balancing | Equal-cost | Equal and unequal-cost |
| AD (Internal) | 120 | 90 |
| Protocol Number | UDP 520 | IP Protocol 88 |

**Key Difference:**

RIP selects routes using hop count, whereas EIGRP uses a composite metric based on bandwidth and delay by default.

---

# PART 4 — Troubleshooting

## 7. Common Problems

| Problem | Possible Solution |
|---|---|
| No RIP routes | Check RIP version and network statements |
| EIGRP neighbors not forming | Check AS number and interface connectivity |
| Ping fails | Verify IP addresses and gateways |
| Interface down | Check cable and `no shutdown` |
| Wrong route selected | Check routing metrics and routing table |
| Missing networks | Verify routing protocol configuration |

### Useful Commands

```bash
show ip interface brief
show ip route
show ip protocols
show running-config
show ip eigrp neighbors
show ip eigrp topology
show ip rip database
```

---

# PART 5 — Network Security

## 8. Security Importance

Routing protocols are important components of network infrastructure.

Security best practices:

1. Use routing authentication where supported.
2. Configure passive interfaces on LAN-facing ports where appropriate.
3. Allow routing updates only from trusted network devices.
4. Monitor unexpected routing changes.
5. Secure router management access.
6. Use ACLs to control unwanted traffic.

**Note:** Dynamic routing protocols do not automatically secure network traffic. Additional security controls are necessary.

---

# 9. Key Takeaways

- RIP is a Distance Vector routing protocol.
- RIP uses hop count to select routes.
- RIP supports a maximum of 15 usable hops.
- RIPv2 supports VLSM and CIDR.
- EIGRP uses the DUAL algorithm.
- EIGRP uses a composite metric.
- EIGRP supports feasible successor backup routes.
- RIP routes appear with `R` in the routing table.
- EIGRP routes appear with `D` in the routing table.
- Both protocols automate route learning.

---

# 10. Practical Learning Checklist

- [ ] Understand RIP and RIPv2.
- [ ] Configure RIP on two routers.
- [ ] Verify RIP routes.
- [ ] Understand EIGRP and DUAL.
- [ ] Configure EIGRP on two routers.
- [ ] Verify EIGRP neighbors.
- [ ] Compare RIP and EIGRP routing tables.
- [ ] Test connectivity using ping.

---

## Next Topic

**OSPF (Open Shortest Path First)**

Learn Link State routing, Area 0, Router ID, DR/BDR election and OSPF configuration.

---

**LEARN → PRACTICE → DOCUMENT → IMPROVE**

#Networking #RIP #EIGRP #DynamicRouting #CiscoPacketTracer #CCNA #NetworkSecurity #CyberSecurity #60DaysNetworkingJourney
