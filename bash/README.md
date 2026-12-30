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

## Notes

- [Introduction](Introduction.md): shebang, comments, running scripts
- [Variables and parameters](Variables-and-Parameters.md): variables, parameters, arithmetic
- [Conditionals](Conditionals.md): `if`, `elif`, `else`, nested `if`
- [Loops and flow control](Loops-and-Flow-Control.md): `for`, `while`, `break`, `continue`
- [Functions and inputs](Functions-and-Inputs.md): defining and calling functions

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
