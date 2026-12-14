# Level 05 – The Search for Hidden Conditions

## Mission Overview

This challenge focuses on searching for files based on specific properties in a Linux directory.

## Challenge Objective

Find a file inside the `inhere` directory that matches the given conditions:
- Human-readable
- 1033 bytes in size
- Not executable

## Concepts Explored

- File searching
- File size filtering
- File permissions
- Directory traversal
- Linux find command

## Commands Used

**1. Navigate to the directory**
```bash
cd inhere
```

**2. Search for the required file**
```bash
find . -type f -size 1033c ! -executable
```

**3. Identify the file type**
```bash
file ./<filename>
```

## Investigation

The directory contains multiple files and subdirectories.

The `find` command helps narrow down the search using specific conditions such as file type, size and executable permissions.

By combining these conditions, the required file can be identified.

## Key Learnings

- `find` searches files and directories.
- `-type f` selects regular files.
- `-size` filters files by size.
- `! -executable` excludes executable files.

## Status

Completed
