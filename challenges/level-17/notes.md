# Level 17 – Comparing Files

## Mission Overview

This challenge introduces file comparison techniques using Linux commands.

## Challenge Objective

Compare the files `passwords.old` and `passwords.new` to identify the line that has changed.

## Concepts Explored

- File comparison
- Text differences
- Linux file utilities
- Diff command
- Password file analysis

## Commands Used

**Compare two files**

```bash
diff passwords.old passwords.new
```

## Investigation

The home directory contains two files with mostly similar content.

The `diff` command compares both files and displays the differences between them.

By examining the output, the changed line can be identified.

## Key Learnings

- `diff` compares two files line by line.
- It displays differences between file contents.
- File comparison helps identify modified information.
- Linux provides useful tools for text analysis.

## Status

Completed
