# Linux Concepts

The ideas behind the commands, in my own words.

## Terminal, shell and operating system

When I type a command, the **shell** interprets it and asks the operating system to carry it out. The **terminal** is just the window I type into.

| Part | What it does | Analogy |
|---|---|---|
| Terminal | The window or interface where I type | Reception desk |
| Shell (e.g. bash, zsh) | Reads my command and translates it into actions | Receptionist |
| Linux OS | Does the actual work with the computer's resources | The organisation |

There are several shells. bash ("Bourne Again Shell") is the most common, and I've switched to **zsh**. To check which shell I'm using:

```bash
echo $SHELL
```

## Anatomy of a command

Commands are text instructions that tell the OS what to do. They're **case-sensitive**: `ls` works, `LS` doesn't.

```
ls      -a       /home/ashraf
command option   argument
```

- **Command:** the program to run
- **Option (flag):** changes how it behaves, e.g. `-a` includes hidden files
- **Argument:** what it acts on, e.g. a folder or file

Every command has a manual page: `man ls`.

## Programs and binaries

Most commands are programs stored as **binary files** (compiled, ready-to-run code), usually in `/usr/bin` or `/bin`. When I type `ls`, the shell searches the folders listed in the `PATH` variable until it finds the `ls` binary, then runs it.

## The file system

- Linux organises everything in a **hierarchy** that starts at the root directory `/`. Every other directory branches from it.
- **Everything is a file**, including devices and processes.

| Directory | What's in it |
|---|---|
| `/` | The root: the top of everything |
| `/home` | Users' personal folders |
| `/root` | The root user's home folder |
| `/etc` | Configuration files (e.g. `/etc/passwd`, `/etc/group`) |
| `/var/log` | Log files (e.g. `/var/log/auth.log`) |
| `/bin`, `/usr/bin` | Programs (binaries) |
| `/tmp` | Temporary files |
| `/dev` | Devices, including `/dev/null` |

## The root user and sudo

- **root** is the all-powerful admin account. A `#` at the end of the prompt means I'm in a root shell; `$` means a normal user.
- **sudo** lets a permitted user run one command with root privileges. Only users on the allowed list (e.g. in the `sudo` group) can use it.
- `sudo su` switches to a root shell. `whoami` confirms who I am, and `exit` returns to my normal user.

**Security angle:** every sudo command is logged. On Ubuntu I can review them with:

```bash
sudo tail /var/log/auth.log
```

This is why working as root all the time is bad practice: running each admin task through sudo leaves an audit trail.

**The most dangerous command:** `rm -rf /`. It forcefully (`-f`) and recursively (`-r`) deletes everything from the root directory down, with no confirmation and no recycle bin.

## File permissions

Permissions control who can **read**, **write** and **execute** a file.

| Permission | On a file |
|---|---|
| `r` read | View the contents |
| `w` write | Change the contents |
| `x` execute | Run it as a program |

They're set separately for three categories:
- **User (u):** the file's owner
- **Group (g):** members of the file's group
- **Others (o):** everyone else

Permissions can be written three ways:

| String | Binary | Octal |
|---|---|---|
| `rwx` | 111 | 7 (4+2+1) |
| `rw-` | 110 | 6 (4+2+0) |
| `r-x` | 101 | 5 (4+0+1) |
| `r--` | 100 | 4 |

So `chmod 750` means user `rwx`, group `r-x`, others nothing.

## Standard streams

Every program has three streams:

| Stream | Number | Default |
|---|---|---|
| Standard input (stdin) | 0 | The keyboard |
| Standard output (stdout) | 1 | The terminal screen |
| Standard error (stderr) | 2 | The terminal screen |

Because output and errors are separate streams, I can send them to different places: results to a file, and errors to `/dev/null`, a special file that discards everything written to it.

## Environment variables

Environment variables are dynamic values that affect how processes behave: user preferences, system paths and configuration. `$HOME`, `$USER`, `$SHELL` and `$PATH` are common ones. The `$` tells the shell to use the variable's *value*.

`PATH` is the most important: it's the list of folders the shell searches for programs.

## Aliases

Aliases are shortcuts for long commands. Like variables, they only last for the current session unless I add them to my shell's config file (`~/.zshrc` for zsh).

## Text files vs binary files

Every file is stored as 1s and 0s. A **bit** is one 1 or 0, and a **byte** is 8 bits, which holds a number from 0 to 255.

The difference is whether those bytes map to readable characters:

- **Text file:** every byte matches a readable character in an agreed table (ASCII, now part of UTF-8). For example, byte 72 is `H` and byte 61 is `=`.
- **Binary file:** some bytes don't match any readable character. Programs, images and compressed files are binary.

**A filename is only a label.** Linux doesn't check extensions. A file called `data.txt` can contain binary data, like a jar labelled "sugar" with salt inside. To find out what's really in a file, look at its contents:

```bash
file data.txt              # "ASCII text" or "data" (= unrecognised binary)
head -c 32 data.txt | xxd  # show the raw bytes; unreadable ones appear as dots
```

I learned this in Bandit 9 → 10, where `data.txt` turned out to be binary.

## Exit codes

Every command leaves behind a number when it finishes, called its **exit code**:

- `0` means success
- anything else means something went wrong

```bash
ls /etc
echo $?        # 0
ls /nonexistent
echo $?        # 2
```

`$?` holds the exit code of the last command. Scripts use exit codes to decide what to do next. VS Code's terminal shows them as coloured dots next to each prompt: blue for 0, red for anything else.

## The terminal window vs the shell inside it

A terminal app is just a window (a **terminal emulator**). It starts a shell process and passes my typing to it. Ubuntu's Terminal app and VS Code's terminal panel are both terminal emulators, and each one starts **its own copy** of bash.

| | Shared between the two windows? |
|---|---|
| Files, my user, installed programs | Yes, it's the same machine |
| Variables I set, current folder (`cd`) | No, each bash has its own memory |

To prove they're separate processes:

```bash
echo $$          # the process ID (PID) of the current shell: different in each window
pstree -s $$     # the chain of parent processes: code → bash, or gnome-terminal → bash
```

`$SHELL` is my **default** shell (from `/etc/passwd`). `$0` is the shell **actually running** right now. They're usually the same, but not always.

What matters isn't the window but **which machine the shell runs on**. VS Code inside my Ubuntu VM gives me Ubuntu's bash. VS Code on Windows gives me PowerShell.

## `find` vs `grep`

| | `find` | `grep` |
|---|---|---|
| Searches | File details: name, size, type, owner, permissions | The text **inside** files |
| Opens the files? | No | Yes, line by line |
| Returns | Paths | Matching lines |
| Pattern style | Wildcards: `*` means "anything" | Regular expressions: `.*` means "anything" |
| Subfolders | Yes, by default | Only with `-r` |

How to choose: if I know something about the **file**, use `find`. If I know something about the **text inside it**, use `grep`. Bandit 5 → 6 and 6 → 7 were `find` jobs; 7 → 8 and 9 → 10 were `grep` jobs.

They can be combined. This lists the `.conf` files that mention "Port":

```bash
find /etc -name "*.conf" -exec grep -l "Port" {} \;
```
