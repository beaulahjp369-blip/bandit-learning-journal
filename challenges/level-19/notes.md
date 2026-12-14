# Level 19 – Setuid Programs and File Permissions

## Mission Overview

This challenge introduces the Setuid permission and how executable programs can run with the file owner's privileges.

## Challenge Objective

Understand and use the provided Setuid executable to access the information required for the next level.

## Concepts Explored

- Setuid permission
- Linux file permissions
- Executable files
- File ownership
- Privilege management

## Commands Used

**1. List files and permissions**

```bash
ls -l
```

**2. Identify the provided executable**

```bash
file bandit20-do
```

**3. View the executable's usage information**

```bash
./bandit20-do
```

## Investigation

The home directory contains a special executable named `bandit20-do`.

This program uses the Setuid permission, allowing it to run with the file owner's privileges rather than the privileges of the user who launches it.

The challenge demonstrates how Linux handles special file permissions and controlled privilege access.

## Key Learnings

- Setuid is a special Linux permission.
- Executable files can run with their owner's privileges when Setuid is enabled.
- `ls -l` displays file permissions and ownership.
- Special permissions must be configured carefully for security.

## Status

Completed
