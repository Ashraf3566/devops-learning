# Loops and Flow Control

## `for` loops

For loops allow you to iterate over a sequence of values and perform repetitive tasks. They are powerful for automating operations and processing data.

Structure (the variable takes on each value in the sequence):

```bash
for variable in sequence
do
    # code to be executed
done
```

For example, using `(( ))` for the arithmetic:

```bash
for (( i=1; i<=5; i++ ))
do
    echo "number: $i"
done
```

![For loop script: counting, looping over an array, and using seq](images/for-loops.png)

An array is a list:

```bash
fruits=("apple" "banana" "pear" "orange")
```

`seq` generates a sequence of numbers, from the first argument (1) up to the second argument (5). The output of `seq` is passed as input to the for loop, and each value is assigned to the variable `number`.

## `while` loops

While loops repeatedly execute a block of code as long as a condition is true. The condition is evaluated before each iteration, and the loop continues until the condition becomes false. The code between `do` and `done` is what gets executed.

![While loop script: a counter, and looping over an array](images/while-loop.png)

In the count example, `((count++))` adds one on each iteration of the loop.

While loops can also be used to process data from arrays or files. In the fruits script:

```bash
fruits=("apple" "banana" "pear")
index=0

while [ $index -lt ${#fruits[@]} ]
do
    echo "fruit: ${fruits[$index]}"
    ((index++))
done
```

- An array called `fruits` is created with three elements: apple, banana and pear.
- `index` keeps track of the current position in the array. It is initialised at 0.
- Each iteration prints the current fruit and increments `index` by 1.
- When `index` reaches 3 the loop exits, as there is no 4th element.

## `break` and `continue`

`break` and `continue` provide additional control in for and while loops. They let you interrupt or skip iterations based on specific conditions.

- `break` immediately exits the innermost loop it is placed in, regardless of the loop's condition.
- `continue` skips the current iteration and carries on with the next one.

![Break and continue used in for and while loops](images/break-and-continue.png)

**In the for loop:** the loop iterates over the numbers 1 to 7. The `if` statement checks whether `i` is equal to 6, using `-eq`. With `break`, the loop stops at 6. With `continue`, the loop skips 6 and continues to 7.

**In the first while loop:** `while true` makes the loop indefinite. `((count++))` increases the count by one, and when the count equals 4, `break` stops the loop.

**In the second while loop:** `continue` skips the iteration where the count is 3 and carries on.
