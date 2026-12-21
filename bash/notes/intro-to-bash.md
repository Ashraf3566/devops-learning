# Intro to Bash Scripting

## What a Bash script is

**Bash** is a shell: the program that reads my commands and asks the operating system to run them. A **Bash script** is a file containing a list of commands for Bash to run automatically.

Why it matters for DevOps: it automates repetitive work, such as setting up servers, installing software, managing files and checking systems.

## The shebang

The first line of a script tells Linux which program should run it:

```bash
#!/bin/bash
```

The shebang is only used when I run the file directly (`./script.sh`). If I run `bash script.sh`, I've already named the program, so the shebang is ignored. A typo such as `#!/bin/bashS` only shows up when running with `./`:

```
bash: ./script.sh: /bin/bashS: bad interpreter: No such file or directory
```

## Running a script

```bash
chmod +x hello.sh   # give it execute permission (a new file doesn't have it)
./hello.sh          # run it. ./ means "the file in this folder"
```

Without `chmod +x`, `./hello.sh` fails with `Permission denied`.

## Variables

```bash
name="Ahmed"          # no spaces around =
echo "Hello, $name"   # $ gets the value
```

`name = "Ahmed"` (with spaces) fails with `name: command not found`. Bash reads the first word of a line as a command to run.

## Quotes

```bash
echo "Hello, $name"   # double quotes: $name is replaced with its value → Hello, Ahmed
echo 'Hello, $name'   # single quotes: everything stays exactly as typed → Hello, $name
```

Quote variables: `"$name"`. If the value is empty or contains spaces, an unquoted `$name` can break a command.

Use straight quotes (`"` and `'`). Curly quotes copied from documents (`“ ”`) aren't quotes to Bash.

## Comments

```bash
# This line is ignored by Bash
```

## Conditionals: `if`

```bash
if [ "$name" = "Alice" ]; then
    echo "Hi Alice!"
fi
```

- `fi` (`if` backwards) closes the block.
- On one line, `fi` needs a `;` before it: `if [ "$name" = "Alice" ]; then echo "Hi Alice!"; fi`. Without it, Bash reads `fi` as more text for `echo`, and the `if` never closes.
- Inside single `[ ]`, `=` is the standard way to compare text.

## Loops

A `for` loop goes through a list I already have:

```bash
for i in 1 2 3; do
    echo "Number $i"
done
```

A `while` loop repeats as long as a condition is true. I use it when I don't know in advance how many repeats are needed.

The same one-line rule applies: `for i in 1 2 3; do echo "Number $i"; done`.

## Functions

```bash
greet() {
    echo "Hello, $1!"
}

greet "Alice"    # Hello, Alice!
greet "Bob"      # Hello, Bob!
```

`$1` is the first **argument** passed in, so one function can be reused with different values. A script works the same way: `./hello.sh Alice` sets `$1` to `Alice`.

## User input

```bash
read -p "Enter your name: " name
echo "Hello, $name!"
```

`read` waits for typing and stores it in `name`. `-p` shows a prompt first.
