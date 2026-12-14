# Level 09 – Exploring Binary Data

## Mission Overview

This challenge focuses on extracting readable information from a file containing non-text data.

## Challenge Objective

Find human-readable strings in `data.txt` that are preceded by several `=` characters.

## Concepts Explored

- Binary data
- String extraction
- Text filtering
- Linux file analysis

## Commands Used

**1. Extract readable strings**

```bash
strings data.txt
```

**2. Search for the required pattern**

```bash
strings data.txt | grep "==="
```

## Investigation

The `data.txt` file contains data that cannot be easily read using normal text-reading commands.

The `strings` command extracts readable character sequences. Combining it with `grep` helps identify lines containing the required pattern.

## Key Learnings

- `strings` extracts readable text from files.
- `grep` searches for specific patterns.
- Pipes connect multiple Linux commands.
- Binary files can contain readable text sequences.

## Status

Completed
