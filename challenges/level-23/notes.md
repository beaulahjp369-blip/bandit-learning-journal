# Level 23 – Automated Script Execution

## Mission Overview

This challenge introduces automated script execution through Cron and explains how scripts can run with different user permissions.

## Challenge Objective

Investigate the scheduled task and understand how scripts placed in its designated directory are processed automatically.

## Concepts Explored

- Cron jobs
- Shell scripting
- Automated execution
- File permissions
- Script ownership
- Linux security

## Commands Used

**1. Inspect Cron configuration**

```bash
ls -la /etc/cron.d/
```

**2. Examine the relevant configuration**

```bash
cat /etc/cron.d/<cron-file>
```

**3. Inspect the referenced script**

```bash
cat /path/to/script
```

## Investigation

The challenge uses a scheduled task that processes scripts from a designated directory.

By examining the Cron configuration and its associated script, we can understand how automated execution works and why file ownership and permissions are important.

## Key Learnings

- Cron automates scheduled tasks.
- Shell scripts can perform multiple operations.
- File permissions control access to scripts.
- Script ownership affects execution privileges.
- Automated tasks must be configured securely.

## Status

Completed
