# Linux

Linux fundamentals, learned and practised through the [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) wargame.

## Topics covered

| Area | Topics |
|---|---|
| Terminal and shell | Terminal vs shell, commands, `man` pages, programs and binaries, bash vs zsh, changing the default shell |
| File system | Linux directory layout, navigating (`ls`, `pwd`, `cd`), files with spaces in their names |
| Files and folders | `touch`, `echo`, `cat`, `head`, `tail`, `cp`, `mv`, `rm`, `mkdir`, `rmdir`, `rm -r` |
| Editing | Vim modes and navigation |
| Users and access | `sudo`, the root user, users, groups |
| Permissions | Read/write/execute, octal and symbolic notation, `chmod`, `chown` |
| Streams | Standard input, output and error, redirection |
| Environment | Environment variables, `PATH`, aliases |

Quiz result: 28/30.

## Sections

- **[Concepts](notes/concepts.md)**: how Linux works, in my own words: shell, file system, root and sudo, permissions, streams
- **[Hands-on labs](labs/README.md)**: exercises I ran on my own VM: users, groups, permissions, redirection, environment variables
- **[Scripts](scripts/)**: small Bash scripts I've written
- **[Bandit levels](bandit/README.md)**: the commands I used and my approach for each level
- **[Command notes](notes/linux-commands.md)**: a quick reference for the commands I've learned
- **[Interview questions](notes/interview-questions.md)**: common Linux interview questions, answered in my own words
- **[Debugging notes](notes/debugging.md)**: problems I hit and how I solved them

## Connecting to Bandit

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

> **Note:** I don't publish level passwords in this repo. They're credentials, and keeping secrets out of Git is a core DevOps habit. Each level documents the commands and reasoning instead.
