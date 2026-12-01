# Network Connectivity Diagnostics

## 1. Objective

Understand how to perform basic network connectivity tests using the `ping` command.

## 2. What is Ping?

`ping` is a network diagnostic utility that uses ICMP Echo Request and Echo Reply messages to test whether a destination can be reached.

It also helps measure round-trip time and observe packet loss.

## 3. Command Studied

```bash
ping -c 4 192.168.0.1
```

### Command Parameters

- `ping`: starts the connectivity test.
- `-c 4`: sends four requests and then stops.
- `192.168.0.1`: destination address used in the laboratory test.

## 4. Important Concepts

### ICMP

Internet Control Message Protocol is used for network diagnostic and error-reporting functions.

### Packet Loss

Packet loss indicates that some transmitted packets did not receive a response within the test conditions.

### Round-Trip Time (RTT)

RTT measures the time between sending a request and receiving its response.

### TTL

Time To Live is a field in the IP header that limits how many router hops a packet can traverse before being discarded.

## 5. Practical Observation

A connectivity test was performed against the local network gateway.

The observed result was:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average round-trip time: approximately 0.487 ms

## 6. Security Relevance

Connectivity diagnostics help with:

- Troubleshooting network problems.
- Understanding communication between devices.
- Identifying network reachability.
- Supporting network monitoring and incident investigation.

A successful ping does not prove that every service or port on a destination is accessible.

## 7. Conclusion

The ping utility is a basic but valuable tool for network diagnostics and understanding IP communication.
