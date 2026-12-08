# Intranet Webpage Unreachable – VLAN Troubleshooting

## Objective and Environment

The Admin is unable to reach the intranet webpage hosted on Server.\\
Investigate and resolve the issue, if possible.\\
\\
Do not modify any ACLs



**Environment:** Cisco Packet Tracer

### Subnets & IP Addressing

| Device   | Interface   | IP Address      |
| -------- | ----------- | --------------- |
| Admin PC | NIC         | 10.10.20.3/24   |
| SW1      | Management  | 10.10.20.2      |
| RTR1     | G0/0/0      | 10.10.20.1/24   |
| RTR1     | G0/0/1      | 10.10.10.1/24   |
| SW2      | Management  | 10.10.10.32     |
| SW2      | VLAN 30 SVI | 10.10.30.1      |
| Server   | NIC         | 10.10.30.250/24 |

**Target URL:** `http://10.10.30.250`

## Troubleshooting Process

### 1. Initial Connectivity Checks

Attempted to access the intranet webpage from Admin PC using the server's IP address. The browser request timed out.



Checked the Admin PC's network configuration:

- IP address: `10.10.20.3`
- Subnet mask: `255.255.255.0`
- Default gateway: `10.10.20.1`
- DNS server: Not configured

Successfully pinged the default gateway and Server, confirming ICMP connectivity to both destinations.



Tested TCP connectivity to the HTTP port:
```
telnet 10.10.30.250 80
```

The remote host did not respond.

### 2. Checking the HTTP Service

Accessed Server's Services tab and verified that HTTP was enabled.



Since the HTTP service was running but the TCP connection failed, continued investigating the network configuration.

### 3. Inspecting RTR1

Checked RTR1's interface configuration:
```
show ip interface brief
```

Verified that the interfaces had the expected addresses:

- G0/0/0: `10.10.20.1`
- G0/0/1: `10.10.10.1`

Inspected the routing table and confirmed that RTR1 had a route to the Server subnet.



Also identified an inbound ACL named `BLOCK_PING` on G0/0/1. No ACLs were modified, respecting the lab's restriction.

### 4. Discovering SW2 Using CDP

SW2's management IP address was not provided in the topology.



Initially, `show cdp neighbor` did not display the expected neighbor because CDP was disabled globally and on the interface facing SW2.



Enabled CDP globally on RTR1:
```
configure terminal
cdp run
end
```

After checking the neighbors again, only SW1 appeared. This indicated that CDP was also disabled on the interface connected to SW2.



Enabled CDP on G0/0/1:
```
configure terminal
interface gigabitEthernet 0/0/1
cdp enable
end
```

After waiting for CDP advertisements, SW2 appeared in the neighbor table.



Used the following command to display detailed neighbor information:
```
show cdp neighbors detail
```

Identified SW2's management IP address:



`10.10.10.32`

### 5. Identifying the VLAN Misconfiguration

Accessed SW2 and checked its interface status:
```
show interfaces status
```

Identified the relevant connections:

| Interface | Connected Device | VLAN |
| --------- | ---------------- | ---- |
| Fa0/1     | RTR1             | 1    |
| Fa0/2     | Server           | 10   |

The Server-facing port, Fa0/2, was assigned to VLAN 10.



Checked the VLAN interfaces:
```
show ip interface brief
```

Found:

- VLAN 10: No IP address assigned
- VLAN 30: `10.10.30.1`

The Server belonged to the `10.10.30.0/24` subnet, while its intended gateway was `10.10.30.1`, associated with VLAN 30.



This revealed that the Server was connected to the wrong VLAN.

### 6. Correcting the VLAN Assignment

Changed the Server-facing interface, Fa0/2, from VLAN 10 to VLAN 30:
```
configure terminal
interface fastEthernet 0/2
switchport mode access
switchport access vlan 30
end
```

Verified the change using:
```
show interfaces status
```

Confirmed that Fa0/2 was now assigned to VLAN 30.

## Testing and Results

Returned to Admin PC and accessed:



`http://10.10.30.250`



The intranet webpage loaded successfully.



The issue was resolved by correcting the Server's switchport VLAN assignment.



No ACLs were modified.

## Key Concepts and Lessons Learned

### VLAN Assignment

A switchport's VLAN determines the Layer 2 broadcast domain to which the connected device belongs.



The Server had an IP address in `10.10.30.0/24`, but its switchport was assigned to VLAN 10. Assigning the port to VLAN 30 placed the Server in the intended Layer 2 network.

### Switched Virtual Interfaces (SVIs)

An SVI provides a Layer 3 interface associated with a VLAN. In this lab, SW2 had an SVI for VLAN 30 with the address `10.10.30.1`, which serves as the Server's intended default gateway.

### Main Takeaway

When troubleshooting connectivity, verify both the device's IP configuration and its switchport VLAN assignment. A correct IP address alone does not guarantee connectivity if the device is connected to the wrong Layer 2 network.
