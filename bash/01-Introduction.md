# Introduction to Bash Scripting

## What is Bash scripting?

- **Bash**: a command-line tool to interact with your computer.
- **Bash script**: a file containing a series of commands you want the computer to execute automatically.

## Why learn it?

- **Automate tasks**: save time on repetitive actions.
- **Manage systems**: handle files, software installs, and system configurations.
- **Boost efficiency**: get more done with less typing.

## Basic concepts at a glance

**Variables** store values:

```bash
name="Ahmed"
echo "Hello, $name"
```

**Conditionals** make decisions with `if` statements:

```bash
if [ "$name" == "Alice" ]; then
    echo "Hi Alice!"
fi
```

**Loops** repeat actions with `for` or `while`:

```bash
for i in 1 2 3; do
    echo "Number $i"
done
```

**Functions** group commands for reuse:

```bash
greet() {
    echo "Hello, $1!"
}
greet "Alice"
```

**User input** gets input from users:

```bash
read -p "Enter your name: " name
echo "Hello, $name!"
```

## Creating and running a script

Use the `touch` command to create a file:

```bash
touch my-first-script.sh
```

Ensure it ends with the `.sh` extension. This indicates it's a bash script.

Because scripts are executables, we have to give the file that permission:

```bash
chmod +x my-first-script.sh
```

To run the script you can use any of these:

```bash
./my-first-script.sh
bash my-first-script.sh
sh my-first-script.sh
```

## The shebang line

Also known as a hashbang. It is the very first line of a script, and it starts with `#!`.

```bash
#!/bin/bash
```

This line tells the OS how to interpret the script. The path after `#!` points to the specific interpreter. Here we are asking the system to interpret the script using the `bash` binary.

## Comments

Comments are lines in a script that are not executed. Instead, they serve as informative text for us. Using them is considered best practice, as it helps others understand your logic.

Anything following the `#` symbol is treated as a comment:

```bash
# This is a single-line comment
```

For multi-line comments, make sure there is a space between `:` and `'`:

```bash
: '
Anything between these quotes
is a multi-line comment
'
```

You can also prevent certain lines of code from running by commenting them out.

## Running scripts from anywhere

`./greet.sh` runs the script from the current directory. To run it from anywhere without specifying its path, place the script in a directory listed in the `PATH` environment variable.

`PATH` tells the shell which directories to search for executable files. A common directory for user scripts is `/usr/local/bin`.

Move the script there. You need `sudo` for this directory. Changing the name at the same time makes it easier to call:

```bash
sudo mv greet.sh /usr/local/bin/greet
sudo chmod +x /usr/local/bin/greet
```

Now you can call it from any directory:

```bash
greet
```

## Tips

- **Start small**: write simple scripts first.
- **Use meaningful names**: this makes your script easier to understand.
- **Test often**: avoid surprises by running your scripts frequently.
