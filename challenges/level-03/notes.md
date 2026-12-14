# Level 03 – The Hidden Discovery

## Mission Overview

This challenge focuses on discovering hidden files inside a Linux directory.

## Challenge Objective

Find a hidden file inside the `inhere` directory and read its contents.

## Concepts Explored

- Hidden files in Linux
- Directory navigation
- File listing
- Linux file naming conventions

## Commands Used

**1. Enter the directory**
```bash
cd inhere
```

**2. List all files**
```bash
ls -la
```

**3. Read the hidden file**
```bash
cat ...Hiding-From-You
```

## Investigation

Initially, a normal file listing may appear empty.

Linux hides files whose names begin with a dot (`.`) when using the standard `ls` command.

The `-a` option displays hidden files along with regular files.

## Key Learnings

- Hidden files generally begin with a dot.
- `ls -a` displays hidden files.
- `cd` helps navigate between directories.
- `cat` displays file contents.

## Status

Completed
