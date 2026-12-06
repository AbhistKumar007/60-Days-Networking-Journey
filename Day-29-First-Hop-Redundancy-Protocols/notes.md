
# Day 29 — First Hop Redundancy Protocols (FHRP)

## 1. Introduction to FHRP

FHRP stands for First Hop Redundancy Protocol.

It is a group of networking protocols that provide gateway redundancy by allowing multiple routers to work together and provide a highly available default gateway.

Normally, devices use a single default gateway to communicate with other networks.

But what happens if that router fails?

- Devices may lose connectivity to other networks.
- Internet access may stop.
- Network communication may be interrupted.

FHRP solves this problem by allowing multiple routers to share a Virtual IP address.

If the active router fails, another router takes over the gateway role.

### Why Do We Need FHRP?

- Prevents a single point of failure.
- Provides gateway redundancy.
- Improves network availability.
- Reduces network downtime.
- Supports reliable enterprise networks.

---

## 2. How FHRP Works

FHRP allows multiple physical routers to act as one logical default gateway.

### Working Process

1. Two or more routers are configured for redundancy.
2. They share a Virtual IP address.
3. End devices use the Virtual IP as their default gateway.
4. One router forwards traffic as the active or master router.
5. Other routers remain ready to take over.
6. If the active router fails, a standby router takes over.

### Basic Topology

```text
             Internet
                |
          --------------
          |            |
         R1            R2
       Active        Standby
          |            |
          --------------
                |
             Switch
                |
          -------------
          |           |
         PC1         PC2
```

Both PCs use the same Virtual IP as their default gateway.

---

## 3. Important FHRP Concepts

### A. Virtual IP Address

A Virtual IP is a shared logical gateway address used by end devices.

Example:

```text
R1 Physical IP: 192.168.1.2
R2 Physical IP: 192.168.1.3
Virtual IP:     192.168.1.1
```

PCs use `192.168.1.1` as their default gateway.

### B. Active Router

The router currently forwarding traffic for the virtual gateway.

### C. Standby Router

A router ready to take over if the active router becomes unavailable.

### D. Failover

Failover is the process of transferring the gateway role from a failed router to another available router.

### E. Virtual MAC Address

FHRP protocols use a virtual MAC address so that end devices can continue sending traffic to the same logical gateway after a role change.

---

# PART 2 — Types of FHRP

## 4. Main FHRP Protocols

There are three major FHRP protocols:

1. HSRP
2. VRRP
3. GLBP

### A. HSRP (Hot Standby Router Protocol)

HSRP is a Cisco-developed gateway redundancy protocol.

It allows multiple routers to provide one virtual gateway.

Important features:
- Cisco-developed protocol.
- Uses Active and Standby routers.
- Provides gateway redundancy.
- Uses a Virtual IP and Virtual MAC.
- Supports priority-based router selection.
- Supports preemption when configured.

Default HSRP timers:
- Hello: 3 seconds.
- Hold: 10 seconds.

Default UDP port: 1985.

### HSRP Working

1. Routers exchange HSRP Hello messages.
2. An Active router is selected.
3. A Standby router is selected.
4. End devices use the Virtual IP.
5. If the Active router fails, the Standby router takes over.

### B. VRRP (Virtual Router Redundancy Protocol)

VRRP is an open-standard gateway redundancy protocol.

It provides a virtual default gateway using multiple routers.

Important features:
- Open standard.
- Uses Master and Backup routers.
- Supports gateway redundancy.
- Uses priority-based election.
- Supports preemption by default.
- Uses IP protocol number 112.

Default VRRP timers:
- Advertisement interval: 1 second.

### VRRP Working

1. Routers participate in a VRRP group.
2. One router becomes the Master.
3. Other routers act as Backup routers.
4. Devices use the Virtual IP as their gateway.
5. If the Master fails, a Backup router becomes Master.

### C. GLBP (Gateway Load Balancing Protocol)

GLBP is a Cisco-developed gateway redundancy protocol.

Unlike basic HSRP and VRRP operation, GLBP can distribute gateway traffic across multiple routers.

Important features:
- Cisco-developed protocol.
- Provides gateway redundancy.
- Supports load balancing.
- Uses Active Virtual Gateway (AVG).
- Uses Active Virtual Forwarders (AVFs).
- Supports multiple forwarding routers.

### GLBP Working

1. Routers join a GLBP group.
2. One router becomes the Active Virtual Gateway.
3. The AVG assigns virtual MAC addresses.
4. Other routers can act as Active Virtual Forwarders.
5. Hosts receive gateway information that distributes traffic across available forwarders.

---

## 5. HSRP vs VRRP vs GLBP

| Feature | HSRP | VRRP | GLBP |
|---|---|---|---|
| Full Form | Hot Standby Router Protocol | Virtual Router Redundancy Protocol | Gateway Load Balancing Protocol |
| Standard | Cisco-developed | Open standard | Cisco-developed |
| Main Roles | Active/Standby | Master/Backup | AVG/AVF |
| Redundancy | Yes | Yes | Yes |
| Load Balancing | Not in basic operation | Not in basic operation | Yes |
| Virtual Gateway | Yes | Yes | Yes |
| IP Protocol/Transport | UDP 1985 | IP Protocol 112 | UDP 3222 |

**Key Difference:**

- HSRP provides gateway redundancy.
- VRRP provides open-standard gateway redundancy.
- GLBP provides gateway redundancy with load balancing.

---

# PART 3 — HSRP Configuration

## 6. Practical Lab — HSRP

### Objective

Configure HSRP between two routers and provide a redundant default gateway for PCs.

### Required Devices

- 2 Cisco Routers.
- 1 Switch.
- 2 PCs.
- Cisco Packet Tracer.
- Ethernet cables.

### Network Topology

```text
             R1
          192.168.1.2
              |
              |
PC1 -------- SW1 -------- R2
              |        192.168.1.3
              |
             PC2

       Virtual Gateway:
         192.168.1.1
```

Both routers and PCs connect to the same LAN through the switch.

### IP Addressing Table

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0 | 192.168.1.2/24 |
| R2 | G0/0 | 192.168.1.3/24 |
| HSRP | Virtual IP | 192.168.1.1 |
| PC1 | NIC | 192.168.1.10/24 |
| PC2 | NIC | 192.168.1.20/24 |

Default Gateway for both PCs:

```text
192.168.1.1
```

---

## 7. Configure Router 1 (Active Router)

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.1.2 255.255.255.0
standby 1 ip 192.168.1.1
standby 1 priority 110
standby 1 preempt
no shutdown

end
```

### Command Explanation

| Command | Purpose |
|---|---|
| `interface gigabitEthernet 0/0` | Selects the LAN interface |
| `ip address` | Configures physical IP |
| `standby 1 ip` | Configures HSRP group 1 Virtual IP |
| `standby 1 priority 110` | Sets HSRP priority |
| `standby 1 preempt` | Allows R1 to reclaim Active role when eligible |

---

## 8. Configure Router 2 (Standby Router)

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.1.3 255.255.255.0
standby 1 ip 192.168.1.1
standby 1 priority 100
no shutdown

end
```

R1 has a higher priority, so it should become Active and R2 should become Standby.

---

## 9. Verify HSRP Configuration

### Check HSRP Status

```bash
show standby brief
```

Displays:
- HSRP group.
- Local router state.
- Active router.
- Standby router.
- Virtual IP address.

### Detailed HSRP Information

```bash
show standby
```

### Check Interface Status

```bash
show ip interface brief
```

### Check Running Configuration

```bash
show running-config
```

Expected result:

```text
R1 = Active
R2 = Standby
Virtual IP = 192.168.1.1
```

---

## 10. Test HSRP Failover

### Step 1

Configure PC1 and PC2 to use:

```text
Default Gateway: 192.168.1.1
```

### Step 2

Test connectivity:

```bash
ping 192.168.1.1
```

### Step 3

Check HSRP status:

```bash
show standby brief
```

### Step 4

Simulate R1 failure by shutting down its LAN interface:

```bash
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# shutdown
```

### Step 5

Check R2:

```bash
show standby brief
```

R2 should take over as Active.

### Step 6

Restore R1:

```bash
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# no shutdown
```

With preemption enabled and higher priority, R1 should regain the Active role after recovery.

**Important:** A brief interruption may occur during failover. Exact behavior depends on timers, platform and configuration.

---

# PART 4 — FHRP and Network Security

## 11. Security Importance

FHRP is important for building reliable enterprise networks.

Security considerations:

1. Use authentication where supported.
2. Restrict access to router management.
3. Monitor unexpected FHRP state changes.
4. Protect Layer 2 infrastructure.
5. Use appropriate VLAN segmentation.
6. Configure priority and preemption carefully.
7. Monitor unauthorized devices participating in redundancy groups.

**Important:** FHRP provides gateway availability, not traffic encryption or complete network security.

---

## 12. Common Troubleshooting

| Problem | Possible Solution |
|---|---|
| No HSRP Active router | Check interface and group configuration |
| Both routers show Active | Check Layer 2 connectivity and HSRP messages |
| Wrong Active router | Verify priority and preemption |
| PCs cannot reach gateway | Check Virtual IP and PC gateway |
| Failover does not occur | Check standby state and interface status |
| HSRP neighbors not communicating | Verify VLAN, subnet and HSRP group |

Useful commands:

```bash
show standby brief
show standby
show ip interface brief
show running-config
show mac address-table
```

---

## 13. Key Takeaways

- FHRP provides default gateway redundancy.
- It prevents a single router from becoming a single point of failure.
- HSRP is Cisco-developed.
- VRRP is an open-standard protocol.
- GLBP provides gateway redundancy and load balancing.
- Virtual IP provides a common default gateway.
- Failover transfers gateway responsibility to another router.
- HSRP uses Active and Standby roles.
- VRRP uses Master and Backup roles.
- GLBP uses AVG and AVF roles.

---

## 14. Learning Checklist

- [ ] Understand FHRP fundamentals.
- [ ] Understand Virtual IP and Virtual MAC.
- [ ] Learn HSRP.
- [ ] Learn VRRP.
- [ ] Learn GLBP.
- [ ] Compare HSRP, VRRP and GLBP.
- [ ] Configure HSRP in Packet Tracer.
- [ ] Verify Active and Standby routers.
- [ ] Test HSRP failover.

---

## Next Topic

**HSRP Part 2 — Advanced HSRP Configuration**

Learn HSRP tracking, authentication, preemption, timers and advanced failover scenarios.

---

**LEARN → PRACTICE → DOCUMENT → IMPROVE**

#Networking #FHRP #HSRP #VRRP #GLBP #CiscoPacketTracer #CCNA #NetworkSecurity #CyberSecurity #60DaysNetworkingJourney
