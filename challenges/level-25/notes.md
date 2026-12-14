# Level 25 – SSH and Alternative Shell Environments

## Mission Overview

This challenge introduces SSH login behavior and alternative shell environments in Linux.

## Challenge Objective

Understand how the provided SSH key is used to access the next account and investigate the restricted environment associated with that account.

## Concepts Explored

- SSH authentication
- Private keys
- Login shells
- Restricted environments
- Linux terminal behavior
- SSH configuration

## Commands Used

**1. Inspect available files**

```bash
ls -la
```

**2. Identify the available SSH key**

```bash
file <key-file>
```

**3. Connect using SSH**

```bash
ssh -i <key-file> bandit26@localhost
```

## Investigation

The challenge provides an SSH private key for accessing the next account.

The account uses an unusual login shell, which affects the normal terminal experience.

This challenge demonstrates how SSH authentication and shell configuration work together when accessing remote Linux accounts.

## Key Learnings

- SSH supports key-based authentication.
- Private keys are used to authenticate users.
- Linux accounts can have different login shells.
- Shell configuration affects terminal behavior.
- SSH provides secure remote access.

## Status

Completed
