# Level 11 – ROT13 Transformation

## Mission Overview

This challenge introduces ROT13, a simple letter-substitution technique used to transform text.

## Challenge Objective

Decode the content in `data.txt`. Each letter has been shifted by 13 positions in the alphabet.

## Concepts Explored

- ROT13 transformation
- Character substitution
- Text decoding
- Linux command-line tools

## Commands Used

**Decode ROT13 text**

```bash
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt
```

## Investigation

The `data.txt` file contains text transformed using ROT13.

The `tr` command translates characters from one set to another. By mapping each alphabet letter to the letter 13 positions away, the original text can be recovered.

## Key Learnings

- ROT13 shifts each alphabet letter by 13 positions.
- The same transformation can encode and decode ROT13 text.
- `tr` is used for character translation.
- Input redirection (`<`) sends file content to a command.

## Status

Completed
