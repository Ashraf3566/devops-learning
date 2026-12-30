# Functions and Inputs

## Basics of functions

Functions allow us to turn our code into modules. They are like mini programs within our bash scripts: they encapsulate a set of instructions and can be called whenever needed.

Structure:

```bash
function_name() {
    # code to be executed
}
```

![Structure of a function](images/functions/structure.png)

### Hello world example

In the hello world example, calling the `hello_world` function outputs the greeting.

![The hello_world function](images/functions/hello-world.png)

### Functions with parameters

Functions also accept parameters, which allows us to pass data to them and makes them more flexible.

In `greet_person`, a local variable called `name` is created, and a parameter is passed to it using `$1`.

![The greet_person function](images/functions/greet-person.png)

## Summary

- Functions are defined using the function name followed by parentheses `()` and then curly braces `{}`.
- The code is encapsulated within the curly braces.
- Functions are called using the function name.
- Functions can also accept parameters.
