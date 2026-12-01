# Network Interfaces in Linux

## 1. Objective

Understand how Linux identifies network interfaces and how to inspect their IP addresses and operational states.

## 2. What is a Network Interface?

A network interface is a hardware or virtual component that allows a computer to communicate over a network.

Examples:

- Ethernet interfaces
- Wireless interfaces
- Loopback interfaces
- Virtual machine interfaces

## 3. Command Studied

```bash
ip -br addr
```

This command displays network interfaces and their IP addresses in a concise format.

## 4. Important Concepts

### Loopback

The loopback interface (`lo`) allows a system to communicate with itself.

Common addresses:

- IPv4: `127.0.0.1`
- IPv6: `::1`

### Ethernet

A physical network interface used for wired communication.

### Virtual Interfaces

Virtualization software can create network interfaces for communication between the host and virtual machines.

### IP Address and CIDR

An IP address identifies a network interface.

CIDR notation specifies the network prefix length. For example, `/24` indicates that the first 24 bits represent the network portion.

## 5. Practical Observation

During the laboratory study, the following interface types were identified:

- `lo`: loopback.
- `enp3s0`: physical Ethernet interface.
- `vmnet1`: VMware Host-only interface.
- `vmnet8`: VMware NAT interface.

The system also displayed IPv6 addresses.

## 6. Security Relevance

Understanding network interfaces helps with:

- Identifying active communication paths.
- Understanding virtual network configurations.
- Investigating network connectivity.
- Identifying which interfaces may expose system services.

## 7. Conclusion

Network interfaces are the foundation of network communication. Their identification and configuration are essential skills for Linux administration and cybersecurity.
