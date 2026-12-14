# Level 06 – The System-Wide Search

## Mission Overview

This challenge focuses on searching for a file across the Linux filesystem using specific ownership and size conditions.

## Challenge Objective

Locate a file that matches the following conditions:

- Owned by user `bandit7`
- Owned by group `bandit6`
- Exactly 33 bytes in size

## Concepts Explored

- Linux file ownership
- Group permissions
- File size
- System-wide searching
- Error redirection

## Commands Used

**1. Search for the required file**

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

**2. Read the identified file**

```bash
cat /path/to/identified-file
```

## Investigation

Unlike previous challenges, the required file is not located in a specific directory.

The `find` command searches across the filesystem using ownership, group and file-size conditions.

The `2>/dev/null` part redirects error messages so that the search results are easier to read.

## Key Learnings

- `find` can search across the entire filesystem.
- `-user` filters files by owner.
- `-group` filters files by group.
- `-size` filters files by size.
- `2>/dev/null` suppresses error messages.

## Status

Completed
