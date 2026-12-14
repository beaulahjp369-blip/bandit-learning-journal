# Level 04 – The File Type Investigation

## Mission Overview

This challenge focuses on identifying different file types in a Linux directory and finding the only human-readable file.

## Challenge Objective

Find the human-readable file inside the `inhere` directory and read its contents.

## Concepts Explored

- File identification
- Human-readable files
- Binary files
- Linux file inspection
- Directory navigation

## Commands Used

**1. Navigate to the directory**
```bash
cd inhere
```

**2. Identify file types**
```bash
file ./*
```

**3. Read the identified file**
```bash
cat ./<filename>
```

## Investigation

The directory contains multiple files with different types of data.

The `file` command helps identify whether a file contains readable text or binary data.

By examining the command output, the human-readable file can be identified.

## Key Learnings

- The `file` command identifies file types.
- Human-readable files contain readable text.
- Binary files contain data that may not display as normal text.
- Linux commands help investigate files efficiently.

## Status

Completed
