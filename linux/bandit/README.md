# OverTheWire Bandit: Level Walkthroughs

Commands used and the approach for each level. Passwords are deliberately left out.

## Progress

| Level | Concept | Status |
|---|---|---|
| 0 → 1 | SSH login, reading a file | ✅ |
| 1 → 2 | Filenames starting with `-` | ✅ |
| 2 → 3 | Filenames with spaces | ✅ |
| 3 → 4 | Hidden files | ✅ |
| 4 → 5 | Finding human-readable files | ✅ |
| 5 → 6 | `find` by size and permissions | ✅ |
| 6 → 7 | `find` across the whole system | ✅ |
| 7 → 8 | `grep` | ✅ |
| 8 → 9 | `sort` and `uniq` | ✅ |
| 9 → 10 | `strings` | ✅ |
| 10 → 11 | Base64 | 🔄 In progress |

---

## Level template

Copy this block for each new level.

```markdown
## Level X → Y

**Goal:** What the level asks for.

**Commands used:**
    command one
    command two

**Approach:** How I worked it out and why the commands work.

**What I learned:** New commands, flags or concepts.
```

---

## Level 0 → 1

**Goal:** Log in over SSH and read the password from a file in the home directory.

**Commands used:**
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls -la
cat readme
```

**Approach:** Connected to the server with SSH, listed the home directory, and found a file called `readme`. `cat` printed its contents.

**What I learned:** SSH uses port 22 by default. `-p 2220` tells it to use a different port, which this server needs.

---

## Level 1 → 2

**Goal:** Read a file called `-`.

**Commands used:**
```bash
ls -la
cat ./-
```

**Approach:** `cat -` doesn't work: many commands treat `-` as "read from standard input" (the keyboard), so `cat` just waits. Writing `./-` makes it a path ("the file called `-` in this folder"), so `cat` opens the file.

**What I learned:** If a filename looks like an option or a special character, put `./` in front of it. See [debugging notes](../notes/debugging.md).

---

## Level 2 → 3

**Goal:** Read a file whose name contains spaces and starts with `--`.

**Commands used:**
```bash
ls -la
cat ./"--spaces in this filename--"
```

**Approach:** The shell splits commands on spaces, so without quotes `cat` would look for several separate files. Quotes keep the name together as one argument. `./` stops the leading `--` being read as an option.

**What I learned:** Two problems can stack up in one filename. Pressing Tab to autocomplete the name lets the shell handle the escaping for you.

---

## Level 3 → 4

**Goal:** Find a hidden file in the `inhere` folder.

**Commands used:**
```bash
cd inhere
ls
ls -la
cat ./...Hiding-From-You
```

**Approach:** Plain `ls` showed nothing. Files whose names start with `.` are hidden, so `ls -la` was needed to see them.

**What I learned:** Hidden files are about tidiness, not security: anyone can see them with `ls -a`. Attackers sometimes use dot-names to hide malicious files, so `ls -la` is a good habit when investigating.

---

## Level 4 → 5

**Goal:** Find the only human-readable file among several files in `inhere`.

**Commands used:**
```bash
cd inhere
file ./*
cat ./-file0X   # the one that file reports as ASCII text
```

**Approach:** Opening each file one by one would be slow and would print binary junk. `file` checks what kind of data each file contains, and `./*` passes it every file in the folder at once (`./` again stops names starting with `-` being read as options).

**What I learned:** `file` identifies file types from their contents, not their names. `*` is a wildcard that the shell expands into every matching filename.

---

## Level 5 → 6

**Goal:** Find a file in `inhere` that is human-readable, exactly 1033 bytes, and not executable.

**Commands used:**
```bash
cd inhere
find -type f -size 1033c
```

**Approach:** There are many folders and files, so searching by hand isn't practical. `find` searches through every subfolder. `-type f` limits results to files, and `-size 1033c` to files of exactly 1033 bytes (`c` means bytes). Only one file matched.

**What I learned:** `find` can filter by type, size, owner and permissions. A stricter version that checks every condition in the level would be `find . -type f -size 1033c ! -executable`, where `!` means "not".

---

## Level 6 → 7

**Goal:** Find a file somewhere on the server that is owned by user `bandit7` and group `bandit6`, and is 33 bytes.

**Commands used:**
```bash
find / -type f -user bandit7 -group bandit6 -size 33c
```

**Approach:** The file could be anywhere, so the search starts from `/`, the top of the file system. Combining `-user`, `-group` and `-size` narrows millions of files down to one.

**What I learned:** Searching from `/` prints lots of "Permission denied" errors for folders I'm not allowed into. Those go to standard error, so adding `2>/dev/null` throws them away and leaves only the real result:
```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

---

## Level 7 → 8

**Goal:** Find the password in `data.txt`, next to the word "millionth".

**Commands used:**
```bash
grep "millionth" data.txt
vim data.txt   # then searched with /millionth
```

**Approach:** `data.txt` is far too big to read by scrolling. `grep` prints only the lines that contain the search word. I also tried opening the file in Vim and using `/millionth` to jump to the match.

**What I learned:** Both work, but `grep` is faster and works in scripts. Vim search is useful when you also want to see the lines around a match.

---

## Level 8 → 9

**Goal:** Find the only line in `data.txt` that appears exactly once.

**Commands used:**
```bash
sort data.txt | uniq -u
```

**Approach:** `uniq -u` prints only lines that aren't repeated, but it only compares lines that are *next to each other*. `sort` puts identical lines together first, then the pipe `|` passes the sorted output into `uniq`.

**What I learned:** Pipes let you chain small commands into one tool. `uniq` on its own, without `sort`, gives the wrong answer.

---

## Level 9 → 10

**Goal:** Find the password in `data.txt`, which is mostly binary data. It sits on one of the few human-readable lines, after several `=` characters.

**Commands used:**
```bash
file data.txt              # reports "data": the file is binary, despite its .txt name
grep -a "====" data.txt    # -a treats the binary file as text
```

Another way that gives cleaner output:
```bash
strings data.txt | grep "=="
```

**Approach:**
1. `grep "=" data.txt` only printed `binary file matches`. grep had found something but wouldn't print it.
2. `file data.txt` said `data`, which proved the file was binary. The `.txt` in its name is just a label.
3. I searched grep's help with `grep --help | grep -i binary` and found `-a` (`--text`). `-I` was a trap: it treats binary files as having no match, so it printed nothing.
4. A single `=` matched lots of random bytes. Several `=` in a row matched only the lines the goal described.
5. Two lines came back, one readable and one junk. The goal says the password is human-readable, so it's the readable one.

**What I learned:** In Linux, the file extension doesn't decide what's inside. Check with `file`. Read option descriptions in the help or man page instead of guessing letters. `strings` is also useful for looking inside binary files: in security work, it's a quick first look at unknown programs.
