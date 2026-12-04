# TCP, UDP, Ports and Sockets in Linux

## 1. Objective

Understand the differences between TCP and UDP, the role of network ports, and how Linux represents network sockets.

## 2. TCP

TCP (Transmission Control Protocol) is a connection-oriented transport protocol.

Characteristics:

- Establishes a connection before data exchange.
- Provides reliable and ordered data delivery.
- Uses acknowledgments and retransmissions.

## 3. UDP

UDP (User Datagram Protocol) is a connectionless transport protocol.

Characteristics:

- Does not establish a connection like TCP.
- Has lower protocol overhead.
- Does not guarantee delivery or ordering.

## 4. Network Ports

Ports identify communication endpoints associated with applications and services.

Common examples:

| Port | Common use |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |

A port number alone does not prove which application protocol is being used.

## 5. Sockets

A socket is a communication endpoint used by applications to exchange data over a network.

A network connection can be identified by information such as:

- Transport protocol.
- Local IP address and port.
- Remote IP address and port.

## 6. Linux Commands Studied

```bash
ss -tuln
sudo ss -tulpn
ss -tan
sudo ss -tnp state established
```

| Option | Meaning |
|---|---|
| `-t` | TCP |
| `-u` | UDP |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Associated processes |
| `-a` | All sockets |

## 7. Important TCP States

- **LISTEN:** waiting for incoming connections.
- **ESTAB:** TCP connection established.
- **TIME-WAIT:** temporary state after connection closure.

## 8. Practical Observation

During the laboratory study, active connections associated with the Brave browser were inspected.

The `ss` command was used to identify TCP connections, while process information was correlated using process IDs and the `ps` command.

## 9. Security Relevance

This knowledge supports:

- Identifying listening services.
- Understanding active network connections.
- Investigating which processes communicate externally.
- Recognizing unnecessary network exposure.
- Supporting network monitoring and incident analysis.

## 10. Conclusion

TCP, UDP, ports, and sockets are fundamental concepts for understanding network communication and analyzing system activity from a cybersecurity perspective.
