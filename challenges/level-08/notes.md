# Level 08 – The Unique Line

## Mission Overview

This challenge focuses on identifying a line of text that appears only once in a file containing repeated lines.

## Challenge Objective

Find the password stored in `data.txt`. It is the only line that occurs exactly once.

## Concepts Explored

- Duplicate data
- Text processing
- Sorting
- Unique line identification
- Linux command pipelines

## Commands Used

**1. Sort the file and identify the unique line**

```bash
sort data.txt | uniq -u
```

## Investigation

The `data.txt` file contains several repeated lines and one unique line.

The `sort` command arranges the lines, while `uniq -u` displays only lines that occur once.

Combining these commands helps identify the required information.

## Key Learnings

- `sort` arranges text lines.
- `uniq` identifies repeated lines.
- `uniq -u` displays unique lines.
- The pipe (`|`) passes output between commands.

## Status

Completed
