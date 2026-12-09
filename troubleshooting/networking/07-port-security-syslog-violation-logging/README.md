# Port Security – Syslog Violation Logging

## 1. Objective and Environment

### Objective

Investigate why port security violations are not appearing on the Syslog server despite port security being configured on the network switches.

The Security team has discovered an unauthorized hub and an additional device connected to the network. The objective is to identify why the violations are not being recorded and ensure that security events are successfully forwarded to the Syslog server.

### Environment

- **Tool:** Cisco Packet Tracer
- **Hosts:** Sales 1, Sales 2, Marketing 1, Marketing 2, Marketing 3, Gaming PC, HR 1, HR 2, Logistics 1, Admin PC
- **Servers:** Syslog server (`172.16.10.251`); DHCP server (`172.16.10.250`)
- **Core switch:** CORE (`172.16.60.1`)
- **Switches:** SW1, SW2, SW3, SW4, SW5
- **Unauthorized device:** Gaming Hub connected to SW3 Fa0/5
- **Department subnets:** Servers (`172.16.10.0/24`), Sales (`172.16.20.0/24`), Marketing (`172.16.30.0/24`), HR (`172.16.40.0/24`), Logistics (`172.16.50.0/24`)
- **Management subnet:** `172.16.60.0/24`
- **Logging:** Syslog configured on network switches, with SW3 forwarding messages to `172.16.10.251`

## 2. Implementation and Configuration

### Initial investigation

Accessed SW3 and inspected its interfaces to identify the connection to the unauthorized hub.

Used:

```cisco
show interfaces status
```

The output identified Fa0/1 as the trunk connection to SW2 and Fa0/2–Fa0/5 as access interfaces.

The Gaming Hub was connected through Fa0/5.

## 3. Troubleshooting Process

### Possible causes

Several possible causes could explain why port security violations were not reaching the Syslog server:

- **Layer 1:** Physical connectivity problems, damaged cables, or disabled interfaces.
- **Layer 2:** Incorrect VLAN assignments, trunk configuration, or switching issues.
- **Layer 3:** Routing problems preventing switches from reaching the Syslog server.
- **Logging configuration:** Incorrect Syslog destination, disabled logging, or an inappropriate logging severity level.
- **Port security configuration:** Incorrect maximum MAC address limits or violation mode settings.

### Port security investigation

To investigate the port security configuration on SW3, executed:

```cisco
show port-security
```

The output showed that the maximum allowed MAC addresses on the affected access ports was two. It also confirmed that the violation mode was set to `restrict`, meaning that traffic from unauthorized MAC addresses would be dropped.

On Fa0/5, only the Marketing PC was connected directly, leaving room for one additional MAC address.

When the Gaming PC connected through the hub generated traffic, its MAC address could be learned as the second secure MAC address. Since the configured maximum was not exceeded, no violation occurred.

This explained why no port security violation messages were generated.

### Corrective configuration

The trunk interface Fa0/1 was excluded because it connects SW3 to SW2 and carries traffic from multiple network devices.

On SW3, the access interfaces Fa0/2–Fa0/5 were updated to use the default maximum of one MAC address.

```cisco
configure terminal
interface range fa0/2 - 5
shutdown
no switchport port-security mac-address sticky
no switchport port-security maximum
no shutdown
end
```

The changes:

- Shut down the affected access interfaces before modifying their configuration.
- Removed the previously learned sticky MAC addresses.
- Removed the explicitly configured maximum of two MAC addresses.
- Restored the default maximum of one MAC address.
- Brought the interfaces back up.

Port security remained enabled, and the existing `restrict` violation mode was preserved.

## 4. Testing and Results

After applying the changes, verified the port security configuration:

```cisco
show port-security
```

The output confirmed that the maximum MAC address limit was now one.

### Traffic generation

Generated traffic from the connected devices using `ipconfig /renew` to test the updated configuration.

**Test 1 – Marketing 3**

Executed `ipconfig /renew` on Marketing 3, which was connected through the Gaming Hub.

No security violation occurred because its MAC address was learned as the first secure MAC address on Fa0/5.

**Test 2 – Gaming PC**

Executed `ipconfig /renew` on the Gaming PC connected through the same hub.

Then checked the port security status on SW3 using:

```cisco
show port-security
```

The output confirmed that a security violation had occurred.

Finally, accessed the Syslog server and inspected its logs.

Port security violation messages were successfully recorded.

**Result: Successful.** The switch detected the unauthorized additional device and forwarded the corresponding security violation messages to the Syslog server.

## 5. Key Concepts and Lessons Learned

- **Port Security Maximum:** Defines the maximum number of secure MAC addresses allowed on an interface.
- **Sticky MAC Learning:** Automatically learns MAC addresses and saves them in the running configuration.
- **Violation Mode Restrict:** Drops traffic from unauthorized MAC addresses, increments the violation counter, and generates a security notification without shutting down the interface.
- **Syslog:** Centralizes network device messages for monitoring and troubleshooting.
- **Hub Security Risks:** A hub allows multiple devices to share a single switch connection, potentially exceeding the intended number of MAC addresses allowed on an access port.

### Key Takeaway

When expected security events are missing from Syslog, verify that the event is actually being generated before troubleshooting message delivery.

In this scenario, the actual issue was that the maximum of two MAC addresses allowed the Gaming PC to connect through the hub without exceeding the configured limit. Changing the maximum to one allowed the switch to detect the additional device and generate the expected violation messages.

With sticky MAC learning, the first device to generate traffic is learned as the secure MAC address. This means connection and traffic-generation order matters: whichever device sends traffic first is trusted, while a subsequent device can trigger a violation if the maximum has already been reached.
