# Lab 3: Permissions and ownership

**Goal:** Change who can read, write and run a file, and who owns it.

## 1. Read the current permissions

```bash
ls -l example.txt
```

The first column (e.g. `-rw-r--r--`) shows permissions for user, group and others. The next two columns are the owner and the group.

## 2. Symbolic method

```bash
chmod u+x,g+r,o-w example.txt   # user: add execute, group: add read, others: remove write
chmod ug=rw,o=r example.txt     # set exact permissions: user and group rw, others r
ls -lah
```

`+` adds, `-` removes, `=` sets exactly.

## 3. Numeric (octal) method

```bash
chmod 750 example.txt   # user rwx (7), group r-x (5), others none (0)
```

## 4. Change ownership

```bash
sudo chown newuser1 example.txt           # change the owner
sudo chgrp admin2 example.txt             # change the group
sudo chown root:admin example.txt         # change both at once
sudo chown -R newuser1:admin my_directory_copy   # a folder and everything in it
```

## 5. A script that sets permissions

I wrote [`set_permissions.sh`](../scripts/set_permissions.sh):

```bash
#!/bin/bash
# Make example.txt executable by its owner
chmod u+x example.txt
echo "Permissions changed for example.txt"
```

A new script can't run until it has execute permission:

```bash
chmod +x set_permissions.sh
./set_permissions.sh
```

## What I learned

- Symbolic is best for small changes ("add execute for the user"). Numeric is best for setting everything at once.
- The script itself needed permissions before it could change permissions. Execute permission is what turns a text file into a program.
- `chmod +x` with no `u`, `g` or `o` gives execute to everyone. `chmod u+x` is safer when only the owner needs it.
