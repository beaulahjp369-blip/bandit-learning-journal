# Level 12 – Hexdump and File Reconstruction

## Mission Overview

This challenge introduces file analysis, hexadecimal representation, and data compression.

## Challenge Objective

Recover the original file from a hexdump stored in `data.txt` and identify the sequence of transformations applied to it.

## Concepts Explored

- Hexadecimal representation
- Hexdump
- File reconstruction
- Compression formats
- File identification

## Commands Used

**1. Create a working copy**

```bash
mktemp -d
```

**2. Convert the hexdump back into binary data**

```bash
xxd -r data.txt > recovered
```

**3. Identify the file format**

```bash
file recovered
```

**4. Inspect available file information**

```bash
xxd recovered | head
```

## Investigation

The original data has been converted into a hexadecimal representation.

The `xxd -r` command reverses the hexdump process and reconstructs the binary file.

The `file` command helps identify the file format. The challenge then involves understanding and reversing the compression layers until the required information can be recovered.

## Key Learnings

- Hexdump represents binary data in hexadecimal form.
- `xxd -r` reconstructs binary data from a hexdump.
- `file` identifies file formats.
- Different compression formats require different extraction methods.
- Temporary directories provide a separate workspace.

## Status

Completed
