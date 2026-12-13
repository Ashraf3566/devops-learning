# Lab 5: Environment variables and aliases

**Goal:** Create temporary and permanent variables and aliases, and extend `PATH`.

## 1. View variables

```bash
printenv          # or: env
echo $HOME        # the $ gets the variable's value
```

## 2. Temporary variable (this session only)

```bash
export MY_VAR="hello world"
echo $MY_VAR
```

It disappears when the terminal closes.

## 3. Permanent variable

I use zsh, so I add it to `~/.zshrc` (for bash it would be `~/.bashrc`):

```bash
vim ~/.zshrc
# at the bottom, add:  export MY_VAR="hello world"
# save and quit:       :wq
source ~/.zshrc   # reload the config without restarting the terminal
echo $MY_VAR
```

## 4. Add a folder to PATH

```bash
export PATH=$PATH:/home/ubuntu
echo $PATH
```

`$PATH:` keeps the existing folders. Now any executable script in `/home/ubuntu` runs by name, without typing `./` first.

## 5. A script that uses environment variables

I wrote [`greet.sh`](../scripts/greet.sh):

```bash
#!/bin/bash
# A simple script to greet the user
echo "Hello, $USER! Welcome to $HOSTNAME."
```

```bash
chmod +x greet.sh
./greet.sh        # Hello, ubuntu! Welcome to <hostname>.
```

## 6. Aliases

```bash
alias                             # list current aliases
alias hello='echo "hello world"'  # create one (this session only)
hello
```

To make it permanent, add the same `alias` line to `~/.zshrc`, then run `source ~/.zshrc`.

## What I learned

- Anything set in the terminal is temporary. The shell's config file makes it permanent.
- Each shell reads its own file. After switching to zsh, settings in `~/.bashrc` no longer apply.
- Writing `export PATH=/home/ubuntu` without `$PATH:` would replace PATH and break every command.
