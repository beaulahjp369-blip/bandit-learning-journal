# Level 20 – Setuid and Network Communication

## Mission Overview

This challenge introduces network communication between two processes and the use of a Setuid executable.

## Challenge Objective

Understand how the provided `suconnect` program communicates with a local service and verifies the required response.

## Concepts Explored

- Setuid programs
- TCP communication
- Localhost
- Network ports
- Client-server communication
- Netcat

## Commands Used

**1. Inspect the available files**

```bash
ls -l
```

**2. View the program information**

```bash
./suconnect
```

**3. Examine local network connections**

```bash
ss -tln
```

## Investigation

The challenge provides a Setuid executable called `suconnect`.

It communicates with a service listening on a local TCP port. The program checks the response received from the service.

This challenge demonstrates how two processes can communicate through a network connection on the same machine.

## Key Learnings

- TCP supports communication between processes.
- Localhost refers to the local system.
- Ports identify network services.
- Netcat can be used to interact with TCP services.
- Setuid programs require careful security handling.

## Status

Completed
