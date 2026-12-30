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

1. [Introduction](01-Introduction.md): shebang, comments, running scripts
2. [Variables and parameters](02-Variables-and-Parameters.md): variables, parameters, arithmetic
3. [Conditionals](03-Conditionals.md): `if`, `elif`, `else`, nested `if`
4. [Loops and flow control](04-Loops-and-Flow-Control.md): `for`, `while`, `break`, `continue`
5. [Functions and inputs](05-Functions-and-Inputs.md): defining and calling functions
6. Working with files (to do)
7. Piping and redirection (to do)
8. Environments and PATH (to do)
9. Error handling and exit codes (to do)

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
