# Linux Process Management

## 1. Objective

Understand how Linux manages running processes and how to inspect their execution, resource consumption, and relationships.

## 2. Commands Studied

| Command | Purpose |
|---|---|
| `ps aux` | Lists running processes |
| `ps -p PID -o ...` | Displays selected information about a process |
| `top` | Monitors processes in real time |
| `pgrep` | Searches for processes by name |
| `pstree -p` | Displays the process hierarchy |
| `systemctl` | Manages and inspects system services |

## 3. Important Concepts

### Process

A process is an instance of a running program. Each process has a unique Process ID (PID).

### PID and PPID

- **PID:** Process Identifier.
- **PPID:** Parent Process Identifier.

The PPID identifies the process that created the child process.

### Threads

Threads are execution units within a process. Threads belonging to the same process share resources, such as memory.

### Process Hierarchy

Linux organizes processes into parent-child relationships.

## 4. Practical Observation

During the study, the Brave browser process hierarchy was inspected using `pstree -p`.

The analysis identified:

- A parent browser process.
- Child processes responsible for separate tasks.
- Threads belonging to individual processes.

The `ss -tnp` command was also used to associate active network connections with running processes.

## 5. Security Relevance

Understanding processes helps with:

- Identifying unexpected processes.
- Investigating resource consumption.
- Understanding application behavior.
- Correlating network connections with applications.
- Supporting system monitoring and incident investigation.

## 6. Conclusion

Process management is an essential Linux administration skill and an important foundation for cybersecurity analysis.
