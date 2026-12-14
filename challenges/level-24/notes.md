# Level 24 – PIN Authentication and Brute-Force Concepts

## Mission Overview

This challenge introduces PIN-based authentication and demonstrates how weak numeric PINs can be vulnerable to brute-force attempts.

## Challenge Objective

Interact with the service running on port 30002 and understand its password-plus-PIN authentication mechanism.

## Concepts Explored

- PIN authentication
- Brute-force attacks
- TCP communication
- Netcat
- Authentication security
- Numeric combinations

## Commands Used

**1. Connect to the local service**

```bash
nc localhost 30002
```

**2. Understand the service response**

Observe how the service responds to submitted authentication data.

## Investigation

The challenge provides a service that requires the current level's password along with a four-digit PIN.

The service checks the submitted authentication information and provides a response indicating whether the attempt is successful.

This challenge demonstrates why short numeric PINs need additional security protections, such as attempt limits and monitoring.

## Key Learnings

- PINs are commonly used as an additional authentication factor.
- Brute force involves trying multiple possible combinations.
- Short PINs have a limited number of possible combinations.
- Network services can validate authentication data.
- Rate limiting helps protect authentication systems.

## Status

Completed
