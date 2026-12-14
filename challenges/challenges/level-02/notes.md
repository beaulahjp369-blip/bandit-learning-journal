# Level 02 – Spaces in Filenames

## Mission Overview

This challenge focuses on handling filenames containing spaces in a Linux environment.

## Challenge Objective

Identify and read a file whose name contains multiple spaces.

## Concepts Explored

- Linux file handling
- Filenames with spaces
- Shell argument parsing
- Quotation marks

## Commands Used

**1. List files**
```bash
ls
```

**2. Read a filename containing spaces**
```bash
cat "./--spaces in this filename--"
```

## Investigation

When a filename contains spaces, the shell may interpret each word as a separate argument.

Using quotation marks allows the complete filename to be treated as a single argument.

## Key Learnings

- How Linux handles filenames with spaces.
- Why quotation marks are useful in shell commands.
- How to access files with unusual names.

## Status

Completed
