# Linux Command Notes

## Listing files: `ls`

| Command | What it does |
|---|---|
| `ls` | Names of visible files in the current folder |
| `ls -la` | Long format, including hidden files, sizes in bytes |
| `ls -lah` | Same as `-la`, but sizes are human-readable (`4.0K`, `1.2M`) |
| `ls -R` | Names only, recursively through every subfolder |
| `ls -lahR` | Full details and hidden files, recursively |

Flags:
- `-l`: long format (permissions, owner, group, size, date, name)
- `-a`: all, including hidden files (names starting with `.`)
- `-h`: human-readable sizes (only works with `-l`)
- `-R`: recursive

## Reading files

| Command | What it does |
|---|---|
| `cat file` | Prints the whole file |
| `less file` | Scrollable viewer (`Space`/`b` to page, `/word` to search, `q` to quit) |
| `head file` | First 10 lines (`-n 20` for 20 lines) |
| `tail file` | Last 10 lines |
| `tail -f file` | Follows the file live as new lines are added (`Ctrl+C` to stop) |
| `tail -F file` | Like `-f`, but survives log rotation |

`head` has no `-f`: it only shows the start of a file, so there's nothing to follow.

## Tricky filenames

| Situation | Command |
|---|---|
| File named `-` | `cat ./-` |
| Filename with spaces | `cat "spaces in this filename"` or `cat spaces\ in\ this\ filename` |
| Filename starting with `-` | `cat ./-file` or `cat -- -file` |

## Files and folders

| Command | What it does |
|---|---|
| `touch file` | Creates an empty file (or updates the timestamp if it exists) |
| `echo "text" > file` | Writes text to a file, replacing what was there |
| `cp a b` | Copies `a` to `b` (`-r` for folders) |
| `mv a b` | Moves or renames `a` to `b` |
| `rm file` | Deletes a file. There is no recycle bin |
| `mkdir dir` | Creates a folder (`-p` creates parent folders too) |
| `rmdir dir` | Deletes a folder, only if it's empty |
| `rm -r dir` | Deletes a folder and everything in it |

Always run `pwd` before `rm -r`. `rm -rf` asks no questions.

## Users, groups and sudo

| Command | What it does |
|---|---|
| `whoami` | Shows the current user |
| `id` | Shows your user ID, group ID and every group you're in |
| `sudo command` | Runs one command as root (admin) |
| `sudo useradd -m -s /bin/bash ana` | Creates user `ana` with a home folder and bash as her shell |
| `sudo passwd ana` | Sets `ana`'s password |
| `sudo groupadd team` | Creates a group called `team` |
| `sudo usermod -aG team ana` | Adds `ana` to `team`, keeping her other groups |
| `su - ana` | Switches to user `ana` |

- `-aG` matters: without `-a`, `usermod -G` *replaces* all of the user's groups.
- Group changes only apply after the user logs in again.
- Where it's stored: users in `/etc/passwd`, groups in `/etc/group`, password hashes in `/etc/shadow` (root-only).

## Permissions

Reading `ls -l` output, e.g. `-rwxr-x---`:

```
-    rwx    r-x    ---
type owner  group  others
```

| Letter | On a file | On a folder |
|---|---|---|
| `r` (4) | Read the contents | List what's inside |
| `w` (2) | Change the contents | Create, rename or delete files inside |
| `x` (1) | Run it as a program | Enter it (`cd`) |

Octal: add the numbers for each group. `rwx` = 7, `r-x` = 5, `r--` = 4, `---` = 0.

| Command | What it does |
|---|---|
| `chmod 750 file` | Owner `rwx`, group `r-x`, others nothing |
| `chmod 640 file` | Owner `rw-`, group `r--`, others nothing |
| `chmod u+x file` | Adds execute for the owner (symbolic) |
| `chmod g-w file` | Removes write from the group |
| `chmod o= file` | Removes all permissions from others |
| `chmod -R 750 dir` | Applies to a folder and everything in it |
| `chown ana file` | Makes `ana` the owner |
| `chown ana:team file` | Sets the owner and the group |
| `chgrp team file` | Changes only the group |

Never fix a permission problem with `chmod 777`. It gives everyone full access. Find out *who* needs *what*, and give only that.

## Standard streams and redirection

| Stream | Number | Default |
|---|---|---|
| Standard input (stdin) | 0 | Keyboard |
| Standard output (stdout) | 1 | Screen |
| Standard error (stderr) | 2 | Screen |

| Command | What it does |
|---|---|
| `cmd > file` | Sends output to a file, overwriting it |
| `cmd >> file` | Adds output to the end of a file |
| `cmd 2> err.txt` | Sends only errors to a file |
| `cmd > out.txt 2>&1` | Sends output and errors to the same file |
| `cmd 2>/dev/null` | Throws errors away |
| `cmd1 \| cmd2` | Sends the output of `cmd1` into `cmd2` as its input |

- `cat file > file` empties the file: the shell clears it *before* `cat` runs.
- Order matters: `> out.txt 2>&1` works, but `2>&1 > out.txt` still prints errors to the screen.

## Environment variables

| Command | What it does |
|---|---|
| `echo $HOME` | Prints a variable |
| `env` | Lists all environment variables |
| `export NAME=value` | Sets a variable for this session and programs started from it |
| `unset NAME` | Removes a variable |
| `export PATH=$PATH:~/scripts` | Adds a folder to `PATH` (keeps the existing folders) |

To make a variable permanent, put the `export` line in your shell's config file, then reload it:
- zsh: `~/.zshrc`, then `source ~/.zshrc`
- bash: `~/.bashrc`, then `source ~/.bashrc`

Each shell reads only its own file. After switching to zsh, settings in `~/.bashrc` no longer apply.

## Aliases

| Command | What it does |
|---|---|
| `alias ll='ls -lah'` | Creates a shortcut called `ll` |
| `alias` | Lists all aliases |
| `unalias ll` | Removes an alias |

Aliases also disappear when the terminal closes. Put them in `~/.zshrc` to keep them.

## Vim basics

| Key | What it does |
|---|---|
| `i` | Insert mode (start typing) |
| `Esc` | Back to normal mode |
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `dd` | Delete the current line |
| `u` | Undo |
| `/word` | Search for `word` (`n` for the next match) |
| `gg` / `G` | Jump to the first / last line |

Search with `/` from normal mode (press `Esc` first). In insert mode, `/word` just types the text into the file.

## Finding files: `find`

| Command | What it does |
|---|---|
| `find . -name "file.txt"` | Find by exact name, from the current folder down |
| `find / -iname "data*" 2>/dev/null` | Name starting with "data", any case, whole system, errors hidden |
| `find . -type f -size 1033c` | Files of exactly 1033 bytes (`c` = bytes) |
| `find . -type f ! -executable` | Files that are **not** executable (`!` = not) |
| `find / -user bandit7 -group bandit6` | Files with a given owner and group |
| `find /var/log -mtime -1` | Changed in the last day |

Always quote the pattern in `-name "*.log"`. Without quotes, the shell expands `*` itself before `find` sees it.

## Searching inside files: `grep`

| Command | What it does |
|---|---|
| `grep "word" file` | Lines containing `word` |
| `grep -i "word" file` | Ignore upper/lower case |
| `grep -n "word" file` | Show line numbers |
| `grep -c "word" file` | Count matching lines |
| `grep -w "word" file` | Whole word only (`cat` won't match `category`) |
| `grep -v "word" file` | Lines that **don't** match |
| `grep -rn "word" .` | Search every file under the current folder |
| `grep -a "word" file` | Treat a binary file as text, so matching lines are printed |
| `grep -I "word" file` | Treat binary files as having no match (skips them) |
| `grep -q "word" file` | Print nothing; only set the exit code (0 = found) |

If grep says `binary file matches`, it found a match but won't print it, because the file isn't plain text. Use `grep -a`, or `strings file | grep "word"`.

To find the right option, search grep's own help:

```bash
grep --help | grep -i binary
```

## Processes and jobs

| Command | What it does |
|---|---|
| `ps aux` | Snapshot of every running process |
| `pgrep nginx` | PIDs of processes called `nginx` |
| `top` / `htop` | Live view of processes (`q` to quit) |
| `sleep 100 &` | Starts a command in the background |
| `jobs` | Lists this terminal's jobs and whether they're Running or Stopped |
| `Ctrl+Z` | **Pauses** (stops) the foreground job. It doesn't move it to the background |
| `bg %1` | Resumes paused job 1 in the background |
| `fg %1` | Brings job 1 back to the foreground |
| `kill <PID>` | Asks a process to stop cleanly (SIGTERM) |
| `kill -9 <PID>` | Forces it to stop (SIGKILL). Last resort: no chance to clean up |
| `killall sleep` | Stops **every** process called `sleep` that I own |

`ps aux | grep nginx` also matches the `grep` command itself, so it can show a result even when nginx isn't running. `pgrep nginx` or `systemctl status nginx` are more reliable.

## Text processing

| Command | What it does |
|---|---|
| `awk -F: '{print $1, $6}' /etc/passwd` | Print columns 1 and 6, split on `:` (username and home folder) |
| `ps aux \| awk '{print $1, $11}'` | Print the user and command columns |
| `sed 's/old/new/g' file` | Replace every `old` with `new` (prints the result) |
| `sed -n '10,20p' file` | Print lines 10 to 20 |
| `sort file \| uniq -u` | Lines that appear only once (`uniq` needs sorted input) |
| `sort file \| uniq -c \| sort -rn` | Count each line, most common first |
| `head -n 10 file \| tail -n 5` | Lines 6 to 10 |

`awk` and `grep` can read a file directly, so `cat file | awk ...` isn't needed.

SOC example, counting failed SSH logins:

```bash
grep -c "Failed password" /var/log/auth.log
```
