# Linux Services and systemd

## 1. Objective

Understand how Linux manages background services and how to inspect their status and configuration.

## 2. What is systemd?

systemd is a system and service manager used by many Linux distributions.

It is responsible for starting and managing system services during system initialization and normal operation.

## 3. What is systemctl?

`systemctl` is the command-line utility used to inspect and manage systemd units.

## 4. Commands Studied

| Command | Purpose |
|---|---|
| `systemctl list-units --type=service --state=running` | Lists running services |
| `systemctl status SERVICE` | Displays service information |
| `systemctl is-active SERVICE` | Checks whether a service is active |
| `systemctl is-enabled SERVICE` | Checks whether a service is enabled at startup |
| `journalctl -u SERVICE -n 10` | Displays recent logs from a service |

## 5. Important Concepts

### Active vs. Enabled

- **Active:** Indicates whether a service is currently running or otherwise active.
- **Enabled:** Indicates whether a service is configured to start automatically during boot.

A service can be active but not enabled, or enabled but currently inactive.

### PID 1

On the studied Linux system, PID 1 is managed by systemd, which acts as the system's initialization and service manager.

## 6. Security Relevance

Service management is important for:

- Identifying unnecessary services.
- Monitoring system components.
- Investigating service failures.
- Understanding the system's attack surface.
- Supporting Linux hardening.

## 7. Conclusion

Understanding systemd and systemctl provides an important foundation for Linux administration, troubleshooting, and cybersecurity.
