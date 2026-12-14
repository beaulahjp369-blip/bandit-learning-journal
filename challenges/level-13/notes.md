# Level 13 – SSH Private Key Authentication

## Mission Overview

This challenge introduces SSH key-based authentication and the use of private keys for secure remote access.

## Challenge Objective

Use the provided SSH private key to authenticate to the next Bandit account and access the required information.

## Concepts Explored

- SSH authentication
- Public and private keys
- SSH private key files
- Secure remote access
- Key-based authentication

## Commands Used

**1. Identify the private key file**

```bash
ls
```

**2. Connect using the provided key**

```bash
ssh -i <private_key_file> bandit14@localhost
```

## Investigation

The home directory contains an SSH private key instead of a password for the next account.

The `-i` option specifies the identity file that SSH should use for authentication.

This demonstrates how SSH key-based authentication allows users to access remote systems securely.

## Key Learnings

- SSH provides secure remote access.
- A key pair contains a public key and a private key.
- The private key must be protected.
- The `-i` option specifies an SSH identity file.
- Key-based authentication is an alternative to password-based authentication.

## Status

Completed
