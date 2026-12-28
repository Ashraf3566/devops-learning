# Scripting with Bash

Notes and scripts from the Bash module of my DevOps learning.

**Status:** In progress

## Topics

- [x] Shebangs, comments and running scripts
- [x] Variables and parameters
- [x] Arithmetic
- [x] Conditionals: `if`, `elif`, `else`, nested `if`
- [X] Loops: `while`, `for`
- [X] Functions
- [X] Reading files
- [X] Exit codes and error handling

## Scripts

| Script | What it does | Concepts used |
|---|---|---|
| `shoe-size.sh` | Gives a different message depending on shoe size | Conditionals |

## How to run

```bash
chmod +x shoe-size.sh
./shoe-size.sh
```

## What I learned

- `-ge` only compares whole numbers, so a size like 10.5 causes an error.

## Next

A script that reads a login log, counts failed SSH attempts per IP and flags any IP over a set limit.
