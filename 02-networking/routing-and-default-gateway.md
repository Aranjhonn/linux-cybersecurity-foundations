# Routing and Default Gateway in Linux

## 1. Objective

Understand how Linux determines where network packets should be forwarded and how the default gateway is used.

## 2. What is Routing?

Routing is the process of determining the path that network packets should follow to reach their destination.

Linux uses a routing table to make these decisions.

## 3. Command Studied

```bash
ip route show
```

This command displays the system's routing table.

## 4. Important Concepts

### Routing Table

A routing table contains information used by the operating system to determine where packets should be sent.

### Default Gateway

The default gateway is the next-hop router used when no more specific route matches the destination.

### Network Prefix

A network prefix identifies a range of IP addresses.

For example, `192.168.0.0/24` represents a network with a 24-bit prefix.

### Route Metric

The metric represents the preference or cost associated with a route. Among otherwise comparable routes, a lower metric is generally preferred.

## 5. Practical Observation

During the laboratory study, the routing table was inspected on Linux Mint.

The analysis identified:

- A default route through the local network gateway.
- A connected route for the Ethernet network.
- Virtual routes associated with VMware NAT and Host-only networking.

## 6. Security Relevance

Routing knowledge helps with:

- Understanding network communication paths.
- Diagnosing connectivity problems.
- Identifying unexpected routes.
- Understanding virtual network isolation.
- Investigating network architecture.

## 7. Conclusion

Understanding routing tables and default gateways is essential for network administration and cybersecurity analysis.
