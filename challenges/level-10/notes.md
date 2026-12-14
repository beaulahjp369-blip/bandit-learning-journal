# Level 10 – Decoding Base64

## Mission Overview

This challenge introduces Base64 encoding and decoding using Linux commands.

## Challenge Objective

Decode the Base64-encoded content stored in `data.txt` to obtain the required information.

## Concepts Explored

- Base64 encoding
- Base64 decoding
- Encoded text
- Linux command-line tools

## Commands Used

**Decode Base64 content**

```bash
base64 -d data.txt
```

## Investigation

The `data.txt` file contains text encoded using Base64.

The `base64` command supports decoding with the `-d` option. Running this command converts the encoded content into readable text.

## Key Learnings

- Base64 is an encoding method used to represent data as text.
- Encoding is not the same as encryption.
- `base64 -d` decodes Base64 content.
- Linux provides built-in tools for handling encoded data.

## Status

Completed
