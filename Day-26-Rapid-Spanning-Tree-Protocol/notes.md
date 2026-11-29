
# Day 26 — Rapid Spanning Tree Protocol (RSTP)

## 1. Introduction to RSTP

RSTP stands for Rapid Spanning Tree Protocol.

It is an improved version of the traditional Spanning Tree Protocol (STP) that provides faster network convergence after topology changes.

- Standard: IEEE 802.1w (original RSTP standard)
- Purpose: Prevent Layer 2 switching loops.
- Main advantage: Faster recovery after link failure.
- Cisco implementation: Rapid PVST+ supports rapid spanning tree per VLAN.

**Simple Definition:** RSTP = Faster STP with quick recovery.

---

## 2. Why Do We Need RSTP?

Traditional STP can take around 30–50 seconds to transition through its listening and learning states after certain topology changes.

This delay can cause:
- Network downtime.
- Packet loss.
- Slow application responses.
- Temporary connectivity problems.

RSTP reduces convergence time by using faster port transitions and improved topology-change handling.

### STP vs RSTP

| Feature | Traditional STP | RSTP |
|---|---|---|
| Standard | IEEE 802.1D | IEEE 802.1w |
| Convergence | Relatively slow | Faster |
| Port states | 5 | 3 |
| Port roles | Root, Designated, Non-designated | Root, Designated, Alternate, Backup |
| BPDU transmission | Mainly Root Bridge originates configuration BPDUs | Every switch sends BPDUs |
| Link recovery | Slower | Faster |
| Loop prevention | Yes | Yes |

---

## 3. RSTP Port States

RSTP uses three port states.

### 1. Discarding
- Port does not forward data frames.
- Learns no MAC addresses.
- Prevents Layer 2 loops.
- Combines traditional Blocking, Listening and Disabled behavior.

### 2. Learning
- Learns MAC addresses.
- Does not forward normal data frames.
- Prepares the switching table.

### 3. Forwarding
- Forwards data frames.
- Learns MAC addresses.
- Participates in normal network communication.

### Flowchart

```text
       RSTP Port
           |
           v
      Discarding
           |
           v
        Learning
           |
           v
       Forwarding
```

Note: These states describe the port's progression; an RSTP port does not necessarily pass through every state during every transition.

---

## 4. RSTP Port Roles

RSTP uses four important port roles.

### 1. Root Port
- Best path toward Root Bridge.
- One Root Port per non-root switch for each spanning-tree instance.

### 2. Designated Port
- Best forwarding port for a network segment.
- Forwards traffic toward that segment.

### 3. Alternate Port
- Backup path toward the Root Bridge.
- Normally remains in Discarding state.
- Can quickly become the Root Port if the current Root Port fails.

### 4. Backup Port
- Backup for a Designated Port on the same shared network segment.
- Normally remains in Discarding state.
- Less common in modern switched Ethernet networks.

---

## 5. RSTP Edge Ports

An Edge Port is a port connected to an end device, such as:
- PC
- Laptop
- Printer
- Server

Edge Ports can transition directly to Forwarding because they are not expected to create a switching loop.

Cisco uses PortFast to configure edge-port behavior.

### Configuration

```bash
enable
configure terminal

interface fastEthernet 0/1
switchport mode access
spanning-tree portfast

end
```

**Important:** Do not configure PortFast on ordinary switch-to-switch links.

Use BPDU Guard to protect edge ports against unexpected BPDUs.

---

## 6. RSTP Link Types

RSTP uses link types to determine how quickly a connection can transition.

### 1. Point-to-Point Link
- Full-duplex connection.
- Common between switches.
- Supports rapid transition through RSTP proposal/agreement mechanisms.

### 2. Shared Link
- Usually half-duplex.
- Multiple devices share a segment.
- Does not use the same rapid point-to-point transition behavior.

### 3. Edge Link
- Connected to an end device.
- Can transition directly to Forwarding.

---

## 7. RSTP Configuration in Cisco IOS

Cisco switches commonly support RSTP through Rapid PVST+.

### Enable Rapid PVST+

```bash
enable
configure terminal

spanning-tree mode rapid-pvst

end
```

### Select Root Bridge

On the switch intended to be the Root Bridge:

```bash
configure terminal

spanning-tree vlan 1 root primary

end
```

Alternatively, configure an explicit priority:

```bash
spanning-tree vlan 1 priority 4096
```

### Configure PortFast on an Edge Port

```bash
configure terminal

interface fastEthernet 0/1
switchport mode access
spanning-tree portfast

end
```

---

## 8. RSTP Verification Commands

### Check Spanning Tree Mode

```bash
show spanning-tree summary
```

Displays the spanning-tree mode and summary information.

### Check STP Information

```bash
show spanning-tree
```

Displays:
- Root Bridge information.
- Port roles.
- Port states.
- Path costs.

### Check VLAN 1

```bash
show spanning-tree vlan 1
```

Displays RSTP information for VLAN 1.

### Check Interface Details

```bash
show spanning-tree interface fastEthernet 0/1 detail
```

Displays detailed spanning-tree information for the selected interface.

### Check Running Configuration

```bash
show running-config
```

Displays the current configuration.

---

## 9. Practical Lab — Configure RSTP

### Objective

Configure Rapid PVST+ and observe how RSTP handles redundant links and topology changes.

### Required Devices

- 3 Cisco 2960 switches.
- 2 PCs.
- Copper Ethernet cables.
- Cisco Packet Tracer.

### Network Topology

```text
             SW1
            /   \
           /     \
         SW2-----SW3
          |       |
         PC1     PC2
```

### Step 1 — Connect Devices

- Connect SW1 to SW2.
- Connect SW1 to SW3.
- Connect SW2 to SW3.
- Connect PC1 to SW2.
- Connect PC2 to SW3.

### Step 2 — Configure RSTP on All Switches

```bash
enable
configure terminal

spanning-tree mode rapid-pvst

end
```

### Step 3 — Configure Root Bridge

On SW1:

```bash
configure terminal

spanning-tree vlan 1 priority 4096

end
```

### Step 4 — Configure PC IP Addresses

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.1.10 | 255.255.255.0 |
| PC2 | 192.168.1.20 | 255.255.255.0 |

Both PCs belong to VLAN 1 and the same IP network.

### Step 5 — Verify RSTP

On each switch:

```bash
show spanning-tree vlan 1
```

Observe:
- Root Bridge.
- Root Port.
- Designated Port.
- Alternate Port.
- Forwarding and Discarding states.

### Step 6 — Test Connectivity

From PC1:

```bash
ping 192.168.1.20
```

Successful replies indicate that the PCs can communicate.

### Step 7 — Test Link Failure

1. Identify an active link between switches.
2. Start a continuous ping between PC1 and PC2.
3. Shut down the selected switch interface:

```bash
configure terminal
interface gigabitEthernet 0/1
shutdown
```

4. Observe whether the alternate path becomes active.
5. Check STP again:

```bash
show spanning-tree vlan 1
```

6. Restore the interface:

```bash
interface gigabitEthernet 0/1
no shutdown
```

**Lab Note:** Exact convergence behavior depends on topology, link type, switch platform and Packet Tracer support. Packet Tracer may simplify some RSTP behavior.

---

## 10. RSTP Security Benefits

RSTP improves network availability and helps maintain a loop-free Layer 2 topology.

Security and reliability benefits:
- Prevents switching loops.
- Reduces network downtime.
- Provides faster recovery from link failures.
- Maintains redundant paths.
- Supports stable network communication.

### Recommended STP Security Features

| Feature | Purpose |
|---|---|
| PortFast | Faster edge-port transition |
| BPDU Guard | Protects edge ports from unexpected BPDUs |
| Root Guard | Prevents unexpected Root Bridge election |
| Loop Guard | Protects against unexpected BPDU loss |
| UDLD | Detects unidirectional links |

---

## 11. Important Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `spanning-tree mode rapid-pvst` | Enables Rapid PVST+ |
| `spanning-tree vlan 1 root primary` | Makes switch the preferred Root Bridge |
| `spanning-tree vlan 1 priority 4096` | Sets STP priority |
| `spanning-tree portfast` | Enables PortFast on an interface |
| `show spanning-tree` | Displays STP information |
| `show spanning-tree vlan 1` | Displays VLAN-specific STP |
| `show spanning-tree summary` | Displays STP summary |
| `show running-config` | Displays current configuration |

---

## 12. Key Takeaways

- RSTP stands for Rapid Spanning Tree Protocol.
- IEEE 802.1w introduced RSTP.
- It is faster than traditional STP.
- RSTP uses three port states: Discarding, Learning and Forwarding.
- It uses four port roles: Root, Designated, Alternate and Backup.
- Alternate Ports provide backup paths.
- Edge Ports can transition directly to Forwarding.
- Cisco Rapid PVST+ provides rapid spanning tree per VLAN.

---

## 13. Learning Progress

- [x] STP Fundamentals
- [x] Root Bridge Election
- [x] PortFast
- [x] BPDU Guard and BPDU Filter
- [x] Root Guard
- [x] Loop Guard
- [x] Rapid Spanning Tree Protocol
- [ ] Configure RSTP in Packet Tracer
- [ ] Learn UDLD

---

## Next Topic

**UDLD — Unidirectional Link Detection**

Learn how switches detect one-way communication links and protect switched networks from potential Layer 2 loops.

---

**LEARN → PRACTICE → DOCUMENT → IMPROVE**

#Networking #RSTP #CiscoPacketTracer #STP #CCNA #NetworkSecurity #CyberSecurity #60DaysNetworkingJourney
