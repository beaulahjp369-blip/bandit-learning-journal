# Level 16 – Port Scanning and Service Identification

## Mission Overview

This challenge introduces network port scanning and identifying services that support secure communication.

## Challenge Objective

Identify the correct service among the available ports in the specified range. Connect to the appropriate SSL/TLS service and obtain the next level's SSH credentials.

## Concepts Explored

- Port scanning
- Network services
- TCP ports
- SSL/TLS
- Nmap
- SSH key authentication

## Commands Used

**1. Scan the specified port range**

```bash
nmap -sV localhost -p 31000-32000
```

**2. Connect to the identified SSL/TLS service**

```bash
openssl s_client -connect localhost:<port>
```

## Investigation

The challenge contains multiple services running on different ports.

The `nmap` command helps identify open ports and service information.

After identifying the appropriate service, an SSL/TLS connection is established to interact with it and retrieve the required credentials.

## Key Learnings

- Port scanning helps identify available network services.
- Nmap can detect open ports and service versions.
- Different ports may run different services.
- SSL/TLS provides encrypted communication.
- SSH keys can be used for authentication.

## Status

Completed
