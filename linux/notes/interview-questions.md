# Linux Interview Questions

Common Linux interview questions, answered in my own words. I practise answering each one out loud without notes.

## 1. What's the difference between a terminal and a shell?

The terminal is the window or interface where you type commands. The shell (e.g. bash or zsh) is the program that interprets those commands and asks the operating system to carry them out.

Analogy: terminal = reception desk, shell = receptionist, Linux OS = the organisation that does the work.

## 2. What happens when you type `ls` and press Enter?

The shell reads and parses the command, separating the command from any options and arguments. It checks whether it's a built-in or an alias. If not, it searches the directories in the `PATH` variable in order until it finds the `ls` binary (usually `/usr/bin/ls`). It runs that program as a new process, which lists the directory and prints the output to the terminal. When it finishes, the shell gives you the prompt back.

## 3. What is the PATH variable? How would you add a directory to it?

`PATH` is an environment variable holding a list of directories, separated by colons, where the shell looks for programs. It lets you type `ls` instead of `/usr/bin/ls`.

```bash
echo $PATH                               # see it
export PATH=$PATH:/home/ashraf/scripts   # add a directory for this session
```

To make it permanent, add the `export` line to the shell's config file and reload it: `~/.zshrc` for zsh (which I use), or `~/.bashrc` for bash.

```bash
source ~/.zshrc
```

`$PATH:` keeps the existing directories. `export PATH=/home/ashraf/scripts` on its own would wipe `PATH` and break every command (the same idea as overwrite vs append).

## 4. What's the difference between `>` and `>>`?

`>` overwrites: it replaces everything in the file. `>>` appends: it adds to the end and keeps what was there.

Logs are always appended. Using `>` on a log file would wipe its history.

## 5. How do you see hidden files? Why are they hidden?

```bash
ls -a     # all files, including hidden
ls -la    # same, with details
```

Files starting with a dot are hidden. They're usually config files (e.g. `.bashrc`, `.ssh`). They're hidden to keep directories tidy and stop people changing settings by accident. It isn't a security feature, because anyone can see them with `ls -a`.

Security angle: attackers sometimes hide malicious files with dot names, so `ls -la` is a useful habit when investigating.

## 6. How would you watch a log file in real time?

```bash
tail -f /var/log/syslog
```

`-f` follows the file and shows new lines as they're written. Press `Ctrl+C` to stop.

## 7. What is `grep -i`? How would you find lines containing "error", ignoring case?

`grep` searches for text. `-i` makes the search case-insensitive.

```bash
grep "error" app.log      # only "error"
grep -i "error" app.log   # "error", "Error", "ERROR"
```

Other useful options:
- `-n` shows line numbers
- `-v` shows lines that don't match
- `-r` searches a folder recursively
- `-c` counts matching lines

SOC example (failed SSH logins):

```bash
grep -i "failed password" /var/log/auth.log
```

## 8. How do you delete a directory that has files in it? What's the risk?

`rmdir` only removes empty directories. For a directory with files in it:

```bash
rm -r foldername
```

Risk: `rm -rf` forces deletion with no confirmation and there's no recycle bin. Run in the wrong place (or as root on `/`), it can wipe the system. Always check your location with `pwd` first.

## 9. Where are config files and log files stored in Linux?

**Config files: `/etc`**
- `/etc/ssh/sshd_config` (SSH settings)
- `/etc/passwd` (user accounts)
- `/etc/hosts`

**Log files: `/var/log`**
- `/var/log/syslog` (general system log on Ubuntu)
- `/var/log/auth.log` (logins and sudo; `/var/log/secure` on RHEL)

**Per-user config:** hidden files in your home directory, e.g. `~/.zshrc`

Many modern systems also use journald, so you can read logs with `journalctl`.

## 10. A command isn't found but you know it's installed. Why might that be?

Most likely the directory containing the program isn't in `PATH`. Find where it lives:

```bash
which programname
find / -name programname 2>/dev/null
```

Then run it with its full path, or add its directory to `PATH`.

Other possibilities: it's installed only for another user, it lacks execute permission, the name is mistyped, or you need to open a new shell or run `source ~/.zshrc` after installing.
