# Level 15 – SSL/TLS Secure Connection

## Mission Overview

This challenge introduces secure network communication using SSL/TLS encryption.

## Challenge Objective

Connect to the service running on port 30001 using SSL/TLS and submit the current level's password to receive the next level's password.

## Concepts Explored

- SSL/TLS
- Secure connections
- OpenSSL
- Network ports
- Encrypted communication

## Commands Used

**Connect using OpenSSL**

```bash
openssl s_client -connect localhost:30001
```

## Investigation

The service requires a secure SSL/TLS connection instead of a normal TCP connection.

The `openssl s_client` command acts as a client and establishes a secure connection with the service.

After the connection is established, the current level's password is submitted to obtain the next level's password.

## Key Learnings

- SSL/TLS protects data during network communication.
- Encryption helps protect information from unauthorized access.
- OpenSSL provides tools for secure communication.
- `s_client` establishes SSL/TLS client connections.
- Secure services may require encrypted connections.

## Status

Completed
