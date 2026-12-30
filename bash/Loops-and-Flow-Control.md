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

### Counting

For example, using `(( ))` for the arithmetic:

```bash
for (( i=1; i<=5; i++ ))
do
    echo "number: $i"
done
```

![For loop counting from 1 to 5](images/loops/for-counting.png)

### Looping over an array

An array is a list:

```bash
fruits=("apple" "banana" "pear" "orange")
```

![For loop over the fruits array](images/loops/for-array.png)

### Using `seq`

`seq` generates a sequence of numbers, from the first argument (1) up to the second argument (5). The output of `seq` is passed as input to the for loop, and each value is assigned to the variable `number`.

![For loop using seq 1 5](images/loops/for-seq.png)

## `while` loops

While loops repeatedly execute a block of code as long as a condition is true. The condition is evaluated before each iteration, and the loop continues until the condition becomes false. The code between `do` and `done` is what gets executed.

![Structure of a while loop](images/loops/while-structure.png)

### Counting

In the count example, `((count++))` adds one on each iteration of the loop.

![While loop counting up to 100](images/loops/while-count.png)

### Looping over an array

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

![While loop over the fruits array](images/loops/while-array.png)

- An array called `fruits` is created with three elements: apple, banana and pear.
- `index` keeps track of the current position in the array. It is initialised at 0.
- Each iteration prints the current fruit and increments `index` by 1.
- When `index` reaches 3 the loop exits, as there is no 4th element.

## `break` and `continue`

`break` and `continue` provide additional control in for and while loops. They let you interrupt or skip iterations based on specific conditions.

- `break` immediately exits the innermost loop it is placed in, regardless of the loop's condition.
- `continue` skips the current iteration and carries on with the next one.

### In a `for` loop

The loop iterates over the numbers 1 to 7. The `if` statement checks whether `i` is equal to 6, using `-eq`. With `break`, the loop stops at 6. With `continue`, the loop skips 6 and continues to 7.

![Break and continue in a for loop](images/loops/break-continue-for.png)

### `break` in a `while` loop

`while true` makes the loop indefinite. `((count++))` increases the count by one, and when the count equals 4, `break` stops the loop.

![Break in a while loop](images/loops/break-while.png)

### `continue` in a `while` loop

`continue` skips the iteration where the count is 3 and carries on.

![Continue in a while loop](images/loops/continue-while.png)
