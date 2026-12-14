# Level 14 – Connecting to a Local Service

## Mission Overview

This challenge introduces network communication through a local service using a specific TCP port.

## Challenge Objective

Submit the current level's password to the local service running on port 30000 to retrieve the next level's password.

## Concepts Explored

- Localhost
- TCP connections
- Network ports
- Netcat
- Client-server communication

## Commands Used

**Connect to the local service**

```bash
nc localhost 30000
```

## Investigation

The challenge provides a service listening on port 30000.

The `nc` (Netcat) command is used to establish a connection with the service.

After connecting, the current level's password is submitted. The service responds with the password for the next level.

## Key Learnings

- `localhost` refers to the local machine.
- TCP enables communication between applications.
- Port numbers identify network services.
- Netcat can establish TCP connections.
- Client-server communication allows data exchange.

## Status

Completed
