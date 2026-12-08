# Rogue DHCP Server Mitigation with DHCP Snooping

## Objective

A rogue DHCP server was connected to the network, causing several PCs to receive incorrect IP configurations.

The objective was to prevent unauthorized DHCP servers from assigning IP addresses and ensure all PCs had valid configurations. The Admin PC was used to remotely access the network devices.

During implementation, an existing OSPF routing problem prevented remote access to the affected access switch and had to be resolved first.

## Environment

- **Simulation:** Cisco Packet Tracer
- **Affected network:** HR, `10.1.40.0/24`
- **HR VLAN:** VLAN 40
- **Legitimate DHCP server:** `10.1.60.250`
- **Admin PC default gateway:** `10.1.5.1`
- **CORE–DSW1 network:** `10.100.1.0/30`
- **CORE interface:** `10.100.1.2`
- **DSW1 interface:** `10.100.1.1`
- **DSW1 OSPF Router ID after correction:** `10.100.1.2`
- **ASW4 management address:** `10.1.40.2`

## Troubleshooting Process

### 1. Initial access attempt

Attempted to access ASW4 from the Admin PC using SSH so DHCP Snooping could be configured, but the connection failed.

A ping to ASW4 showed a response from the default gateway at `10.1.5.1`, indicating that the gateway did not have a route to the destination network.

### 2. Investigating the routing table

Since DSW1 was the Admin PC's default gateway, its routing table was inspected:

```text
show ip route
```

The routing table contained no route to `10.1.40.0/24` and no default route.

According to the topology, DSW1 was supposed to participate in OSPF and learn the remote networks through CORE. The OSPF neighbor relationship was checked:

```text
show ip ospf neighbor
```

CORE appeared as an OSPF neighbor, but its state was stuck at `EXSTART` instead of reaching `FULL`.

EXSTART is the stage where two OSPF routers begin negotiating the exchange of their routing databases. Since the relationship with CORE remained in this state, the routers were not progressing to database synchronization.

### 3. Investigating the OSPF relationship

An MTU mismatch is a common cause of an OSPF neighbor getting stuck in EXSTART. DSW1's Fa0/1 interface was checked and found to be using the default MTU of 1500.

The next idea was to access CORE and check its MTU as well. However, attempting to connect to CORE resulted in accessing DSW1 instead. This led to an investigation of the interface addressing.

According to the network diagram, CORE's address on the shared link should have been `10.100.1.2`. The interface configuration was inspected:

```text
show ip interface
```

This revealed that CORE had incorrectly been assigned `10.100.1.1`, the same IP address as DSW1's interface. CORE's interface IP address was corrected to `10.100.1.2`.

With the interface addressing corrected, the OSPF Router IDs were investigated:

```text
show ip ospf neighbor
show ip ospf
```

All routers in an OSPF domain must have unique Router IDs. OSPF selects its Router ID using the following priority:

1. A statically configured Router ID under the OSPF process.
2. The highest IP address assigned to a loopback interface.
3. The highest IP address assigned to an active physical interface.

Neither CORE nor DSW1 had a statically configured Router ID or a loopback interface. Both had automatically selected `10.100.1.1` as their Router ID.

DSW1 was assigned a unique Router ID:

```cisco
configure terminal
router ospf 1
router-id 10.100.1.2
do clear ip ospf process
```

The OSPF process was reset to apply the new Router ID.

After these corrections, DSW1's routing table showed the route to ASW4's network, `10.1.40.0/24`, providing the necessary routing information to access the switch.

### 4. Accessing ASW4

With the necessary routing information available, SSH access to ASW4 became possible from the Admin PC using the provided credentials.

The interface status command was used to identify each ASW4 interface and the device connected to it:

```text
show interfaces status
```

The relevant interface connections were identified:

| ASW4 interface | Connected device |
|---|---|
| Fa0/1 | DSW2 |
| Fa0/2 | HR1 |
| Fa0/3 | HR2 |

Fa0/1 was the uplink toward the rest of the network and the legitimate DHCP server.

### 5. Enabling DHCP Snooping

The initial DHCP Snooping status was checked:

```text
show ip dhcp snooping
```

DHCP Snooping was disabled. It was enabled globally and specifically for VLAN 40, which carries the HR network:

```cisco
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 40
```

### 6. Configuring the trusted interface

DHCP Snooping uses trusted and untrusted interfaces to control which DHCP messages are allowed through the switch.

The uplink toward DSW2 was configured as trusted because legitimate DHCP server responses arrive through this interface:

```cisco
interface fa0/1
ip dhcp snooping trust
end
```

Fa0/2 and Fa0/3 remained untrusted because they connect to end devices.

This allows legitimate DHCP server responses through the trusted uplink while blocking unauthorized DHCP server responses received on untrusted ports.

## Testing and Results

The DHCP Snooping configuration was verified:

```text
show ip dhcp snooping
```

Fa0/1 was confirmed as a trusted interface, while the client-facing interfaces remained untrusted.

The HR PCs initially had incorrect addresses:

| PC | Initial IP address | IP address after renewal |
|---|---|---|
| HR1 | `20.20.20.2` | `10.1.40.10` |
| HR2 | `20.20.20.1` | `10.1.40.11` |

The `ipconfig /renew` command was used on the PCs to renew their DHCP leases and obtain new IP addresses from the legitimate DHCP server. The remaining affected PCs were also renewed using the same command and checked after routing was restored.

All PCs received valid IP configurations, and the Packet Tracer activity reported completion.

## Key Concepts and Lessons Learned

- **DHCP Snooping:** Protects a network against rogue DHCP servers by controlling which interfaces can receive DHCP server messages.
- **Trusted and untrusted interfaces:** Trusted interfaces allow legitimate DHCP server responses, while untrusted interfaces prevent unauthorized server responses.
- **VLAN-specific configuration:** DHCP Snooping can be enabled for selected VLANs rather than the entire network.
- **OSPF Router ID selection:** OSPF uses a manually configured Router ID first, followed by the highest loopback IP, and finally the highest active physical interface IP.
- **Unique Router IDs:** Each OSPF router must have a unique Router ID within the OSPF routing domain.
- **IP addressing:** Devices on the same subnet must use unique interface IP addresses. A duplicate IP can cause communication problems.
- **End-to-end verification:** Fixing the underlying network problem does not automatically correct existing DHCP leases. Clients must renew their addresses, and their configurations must be verified afterward.

The main lesson was that implementing a security solution can require resolving existing network problems first. The original task was to prevent rogue DHCP servers, but reaching the affected switch exposed an OSPF issue that also affected the clients' ability to reach the legitimate DHCP server. Resolving both problems and renewing the affected leases was necessary to complete the task.
