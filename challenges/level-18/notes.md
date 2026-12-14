# Level 18 – Understanding Restricted Shell Access

## Mission Overview

This challenge introduces restricted shell environments and remote command execution through SSH.

## Challenge Objective

Access the account and retrieve the required information from the home directory, even though the normal login shell behaves differently.

## Concepts Explored

- SSH
- Restricted shell access
- Remote command execution
- Linux file permissions
- Shell configuration

## Commands Used

**1. Execute a command through SSH**

```bash
ssh bandit18@bandit.labs.overthewire.org <command>
```

**2. List files in the home directory**

```bash
ls -la
```

## Investigation

The account is configured to behave differently during a normal SSH login.

Instead of relying on an interactive shell, SSH can execute a specified command remotely.

This challenge demonstrates how shell configuration can affect the way users interact with a remote system.

## Key Learnings

- SSH supports remote command execution.
- Login shells can be configured differently.
- Restricted environments may limit normal shell access.
- Linux permissions control access to files and directories.

## Status

Completed
