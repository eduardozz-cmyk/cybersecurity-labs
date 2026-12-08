# VoIP Troubleshooting – Phones Unable to Place Calls

## Objective

Users are reporting that Phone1 and Phone2 are unable to place calls.
Initial investigation shows that both phones have successfully powered on, 
but communication is failing. Output from the phones has been attached
on page 2.

## Environment

- **Simulation:** Witty Networks troubleshooting lab
- **Affected devices:** Phone1 and Phone2
- **Comparison device:** Phone3
- **Voice VLAN:** VLAN 60
- **Voice network:** `10.1.60.0/24`

### Initial Phone IP Addresses

| Phone | Initial IP address | Network |
|---|---|---|
| Phone1 | `10.0.20.8` | Sales – VLAN 20 |
| Phone2 | `10.0.40.10` | Logistics – VLAN 40 |
| Phone3 | `10.1.60.11` | Phones – VLAN 60 |

According to the network legend, the `10.1.60.0/24` network belongs to the phones. However, Phone1 and Phone2 received IP addresses from the connected PC networks instead of the voice VLAN. Phone3 already had an address in the correct phone network.

This suggested that Phone1 and Phone2 were not using the voice VLAN, while Phone3 provided a working comparison.

### Relevant VLANs

| VLAN | Purpose | Subnet |
|---|---|---|
| 20 | Sales | `10.0.20.0/24` |
| 40 | Logistics | `10.0.40.0/24` |
| 60 | Phones | `10.1.60.0/24` |

## Troubleshooting Process

### 1. Inspecting ASW4

Connected to ASW4 using the provided credentials and checked the switch's interface status:

```text
show interface status
```

The output showed that FastEthernet0/5 was connected and assigned to VLAN 20.

Next, inspected the interface configuration:

```text
show running-config
```

The relevant configuration was:

```cisco
interface FastEthernet0/5
 description Sales_2_and_Phone1
 switchport access vlan 20
 switchport voice vlan 60
 no cdp enable
 spanning-tree portfast
```

The interface already had VLAN 20 configured for regular data traffic and VLAN 60 configured as its voice VLAN.

However, `no cdp enable` indicated that CDP was disabled on this interface.

### 2. Verifying CDP

Before changing the configuration, checked whether CDP was enabled globally:

```text
show cdp
```

The output confirmed that CDP was running on the switch.

This indicated that CDP was not disabled globally; it was specifically disabled on the phone's interface.

### 3. Enabling CDP on ASW4

Enabled CDP on FastEthernet0/5:

```cisco
configure terminal
interface fastEthernet 0/5
cdp enable
end
```

Afterward, inspected the interface configuration again to verify that `no cdp enable` was no longer present.

### 4. Applying the Same Fix on ASW5

Since Phone2 was experiencing the same issue, inspected its connection on ASW5.

The affected phone interface was also FastEthernet0/5.

Enabled CDP on that interface:

```cisco
configure terminal
interface fastEthernet 0/5
cdp enable
end
```

## Testing and Results

After enabling CDP on both affected interfaces, allowed the phones some time to update their network configuration and complete registration.

Both Phone1 and Phone2 eventually displayed their four-digit extensions in the top-right corner of their screens, matching the expected lab result.

The lab was completed successfully.

## Key Concepts and Lessons Learned

### Voice VLAN and Access VLAN

A single switch interface can carry traffic for both a regular data VLAN and a voice VLAN.

In this lab:

- VLAN 20 carried Sales department traffic.
- VLAN 40 carried Logistics department traffic.
- VLAN 60 carried telephone traffic.

The connected computer uses the access VLAN, while the IP phone uses the voice VLAN. The phone tags its voice traffic for the voice VLAN, while regular PC traffic is carried through the access VLAN.

### CDP (Cisco Discovery Protocol)

CDP is a Cisco proprietary Layer 2 protocol that allows directly connected Cisco devices to discover information about their neighboring devices.

In this lab, the IP phone relied on CDP to learn which voice VLAN it should use. Although the voice VLAN was already configured on the switchport, disabling CDP on the interface prevented the phone from learning that information.

### Global and Interface-Level Configuration

CDP can be enabled globally while being disabled on an individual interface.

The `show cdp` command confirmed that CDP was operating globally, but inspecting the interface configuration revealed that it had been disabled specifically on FastEthernet0/5.

### Main Takeaway

A correctly configured voice VLAN is not enough if the phone cannot discover it. When troubleshooting VoIP connectivity, checking both the switchport's voice VLAN configuration and its CDP/LLDP settings is important.
