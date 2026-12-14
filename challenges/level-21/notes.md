# Level 21 – Scheduled Tasks with Cron

## Mission Overview

This challenge introduces Cron, a Linux utility used to schedule commands and scripts automatically.

## Challenge Objective

Investigate the scheduled tasks configured on the system and understand how a Cron job performs the required operation.

## Concepts Explored

- Cron
- Scheduled tasks
- Cron directories
- Shell scripts
- Automated execution
- Linux system administration

## Commands Used

**1. List Cron configuration directories**

```bash
ls -la /etc/cron.d/
```

**2. Inspect the relevant Cron configuration**

```bash
cat /etc/cron.d/<cron-file>
```

**3. Examine the referenced script**

```bash
cat /path/to/script
```

## Investigation

The system contains scheduled tasks configured through Cron.

Cron executes commands automatically according to a schedule. By inspecting the configuration and the referenced script, the challenge reveals how automated tasks operate.

## Key Learnings

- Cron schedules commands for automatic execution.
- `/etc/cron.d/` contains system-wide Cron configurations.
- Cron jobs can execute shell scripts.
- Scheduled tasks are commonly used for system maintenance and automation.
- Configuration files help explain how background tasks work.

## Status

Completed
