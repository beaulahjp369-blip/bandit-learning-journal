# Level 22 – Understanding Cron Scripts and MD5 Hashing

## Mission Overview

This challenge introduces automated Cron jobs, shell scripts, and MD5 hashing.

## Challenge Objective

Examine the scheduled script and understand how it generates a filename using a hashing process to locate the required information.

## Concepts Explored

- Cron jobs
- Shell scripting
- MD5 hashing
- Command substitution
- File handling
- Automated tasks

## Commands Used

**1. Inspect Cron configuration**

```bash
ls -la /etc/cron.d/
```

**2. Read the relevant Cron configuration**

```bash
cat /etc/cron.d/<cron-file>
```

**3. Inspect the referenced script**

```bash
cat /path/to/script
```

## Investigation

The Cron configuration points to a shell script that runs automatically.

The script uses command substitution and MD5 hashing to generate a filename. Understanding each command helps explain how the scheduled task determines where its output is stored.

## Key Learnings

- Cron executes scheduled tasks automatically.
- Shell scripts combine multiple Linux commands.
- MD5 generates a hash value from input data.
- Command substitution stores command output in a variable.
- Script analysis helps understand automated processes.

## Status

Completed
