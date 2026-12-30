# Conditionals

## `if` statements

If statements let you introduce decision-making logic into your scripts. They execute different code blocks based on specific conditions, which controls the flow of the script.

Structure:

```bash
if [ condition ]
then
    # code block to be executed
fi
```

### Comparing numbers

| Operator | Meaning |
|---|---|
| `-eq` | equal to |
| `-ne` | not equal to |
| `-gt` | greater than |
| `-ge` | greater than or equal to |
| `-lt` | less than |
| `-le` | less than or equal to |

```bash
age=25

if [ $age -gt 18 ]
then
    echo "you are an adult"
fi
```

### Logical operators

If statements become more powerful when combined with logical operators: `&&` means and, `||` means or.

```bash
grade=85

if [ $grade -ge 90 ] && [ $grade -le 100 ]
then
    echo "excellent"
fi
```

The above will not print anything, because both conditions need to be met.

### Comparing strings

`==` means equal to and `!=` means not equal to. The spaces around the operator are required:

```bash
name="Alice"

if [ "$name" == "Alice" ]
then
    echo "hello Alice"
fi
```

## `else` and `elif`

`else` provides an alternative code block if the `if` condition is not true. It does not take a `then`:

```bash
age=15

if [ "$age" -ge 18 ]
then
    echo "you are an adult"
else
    echo "you are not an adult"
fi
```

`elif` checks another condition:

```bash
score=85

if [ "$score" -ge 90 ]
then
    echo "Excellent"
elif [ "$score" -gt 80 ]
then
    echo "good"
else
    echo "better luck next time"
fi
```

## Nested `if` statements

Nested if statements let us embed if statements within if statements. The benefit is that they allow evaluation of multiple conditions.

```bash
age=18
grade=85

if [ $age -gt 18 ]; then
    echo "you are eligible based on age"
    if [ $grade -ge 80 ]; then
        echo "you are eligible based on grade"
        echo "congrats you are eligible"
    else
        echo "sorry, your grade is not high enough"
    fi
else
    echo "sorry, you are not eligible"
fi
```

Which would it print?
