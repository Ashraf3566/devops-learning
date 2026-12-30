# Variables and Parameters

## Variables

Variables are like containers that hold data such as strings, numbers or arrays. They let you store values that can be accessed or modified throughout a script.

To create a variable, assign a value to it using the assignment operator `=`. There must be no spaces around the `=`:

```bash
#!/bin/bash

greeting="Hello world"
echo $greeting
```

Use `$` to access the value of a variable.

Variables can hold numbers:

```bash
count=433
echo $count
```

They can hold an array (a list), with items separated by spaces:

```bash
fruits=("apple" "banana" "orange")
```

You can also use variables within strings:

```bash
name="Ashraf"
echo "hello, $name"
```

## Parameters

Parameters let you pass input to a script from the command line. This allows you to customise the behaviour of the script and makes it more versatile.

You pass parameters after the script name:

```bash
./script.sh parameter1 parameter2 parameter3
```

You can access them using the special variables `$1`, `$2` and `$3`. To access all of the parameters in one go, use `$@`:

```bash
#!/bin/bash

echo "Parameter 1: $1"
echo "Parameter 2: $2"
echo "Parameter 3: $3"
echo "All parameters: $@"
```

`$1` grabs the value of parameter 1.

## Arithmetic expansion

Arithmetic calculations are performed inside `$(( ))`:

```bash
num1=5
num2=10
result=$((num1 + num2))
echo "The result of $num1 and $num2 is: $result"
```

Result:

```
The result of 5 and 10 is: 15
```

Example with a rectangle:

```bash
length=5
width=10
area=$((length * width))
perimeter=$((2 * (length + width)))
echo "Rectangle area is: $area"
echo "Rectangle perimeter is: $perimeter"
```

### With parameters

Arithmetic expansion also lets us take input from the user or from command-line arguments, and perform calculations based on it.
