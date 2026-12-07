# DNS Troubleshooting – SSH by Hostname Failing

## Objective

The Admin located off ASW5 is complaining that they are unable to ssh into the network infrastructure devices using the hostname. They have validated they can ping the DNS server. Investigate and resolve the issue, if possible.

## Environment

- **Simulation:** Witty Networks troubleshooting lab
- **Affected device:** Admin2 (connected to ASW5)
- **DNS Server:** `172.31.1.4`
- **DHCP Server:** Connected to ASW8
- **Test device:** ASW8 (`172.31.1.8`)

## Troubleshooting Process

### 1. Testing SSH Connectivity

First, connected to ASW8 using its IP address:

```bash
ssh -l admin 172.31.1.8
```

The connection was successful.

Then attempted to connect using the hostname:

```bash
ssh -l admin ASW8
```

The connection failed with the following error:

```text
Could not open connection to the host on port 22: Connection failed
```

This suggested a possible hostname resolution issue.

### 2. Testing DNS Resolution

On Admin2, attempted to resolve ASW8:

```bash
nslookup ASW8
```

The request timed out.

Checked Admin2's network configuration using:

```bash
ipconfig /all
```

The configured DNS server was `172.31.1.3`.

Admin2 could ping this address successfully, confirming basic IP connectivity.

### 3. Checking the DNS Server

Opened the DNS Server connected to ASW8 and checked **Services → DNS**.

The DNS service was enabled.

The DNS records contained the following A record:

| Name | Type | Address |
|---|---|---|
| ASW8 | A | `172.31.1.8` |

The hostname record existed and pointed to the correct IP address.

### 4. Inspecting the DHCP Scopes

Since Admin2's IP Configuration tab was locked, inspected the DHCP Server under **Services → DHCP**.

Both the `AdminPool` and `serverPool` were configured to distribute `172.31.1.3` as their DNS server.

However, the DNS Server's actual network configuration showed:

| Setting | Value |
|---|---|
| IP Address | `172.31.1.4` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `172.31.1.1` |

This revealed that the DHCP scopes were distributing an incorrect DNS server address.

### 5. Verifying the Correct DNS Server

Before changing the DHCP configuration, tested connectivity to the actual DNS Server:

```bash
ping 172.31.1.4
```

The server responded successfully.

Then explicitly queried it:

```bash
nslookup ASW8 172.31.1.4
```

The lookup succeeded and returned:

```text
Server: 172.31.1.4
Address: 172.31.1.4

Non-authoritative answer:
Name: ASW8
Address: 172.31.1.8
```

This confirmed that the DNS server at `172.31.1.4` was responding correctly and could resolve the hostname.

### 6. Correcting the DHCP Configuration

On the DHCP Server, under **Services → DHCP**, updated the DNS Server field in both affected pools:

- `AdminPool`: changed `172.31.1.3` to `172.31.1.4`.
- `serverPool`: changed `172.31.1.3` to `172.31.1.4`.

Then returned to Admin2 and renewed its DHCP lease:

```bash
ipconfig /renew
```

After renewing the lease, checked the configuration again:

```bash
ipconfig /all
```

The DNS Server address was now `172.31.1.4`.

## Testing and Results

Tested DNS resolution again from Admin2:

```bash
nslookup ASW8
```

The hostname resolved successfully to `172.31.1.8` without timing out.

Finally, tested SSH connectivity using the hostname:

```bash
ssh -l admin ASW8
```

The SSH connection was successful, resolving the original issue.

## Key Concepts and Lessons Learned

### DNS Resolution

DNS translates hostnames into IP addresses, allowing devices to communicate using names instead of numerical addresses.

### DNS Records

An A record maps a hostname to an IPv4 address. The ASW8 record correctly pointed to `172.31.1.8`.

### DHCP Scopes

DHCP distributes network configuration to clients, including their DNS server address. Incorrect DNS information in a DHCP scope can prevent clients from resolving hostnames even when the DNS service itself is functioning correctly.

### DNS vs. IP Connectivity

Successfully pinging a DNS server only confirms IP connectivity. It does not guarantee that the server is responding to DNS queries.

### DHCP Lease Renewal

After correcting a DHCP scope, clients may need to renew their leases to receive the updated configuration.

### Main Takeaway

The DNS service and hostname record were functioning correctly. The actual problem was that the Admin and Server DHCP scopes were distributing the wrong DNS server IP address. Correcting both scopes and renewing the client's DHCP lease restored hostname resolution and SSH connectivity.
