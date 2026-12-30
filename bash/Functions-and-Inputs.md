# Functions and Inputs

## Basics of functions

Functions allow us to turn our code into modules. They are like mini programs within our bash scripts: they encapsulate a set of instructions and can be called whenever needed.

Structure:

```bash
function_name() {
    # code to be executed
}
```

![Function script: hello_world and greet_person](images/functions.png)

In the hello world example, calling the `hello_world` function outputs the greeting.

### Functions with parameters

Functions also accept parameters, which allows us to pass data to them and makes them more flexible.

In `greet_person`, a local variable called `name` is created, and a parameter is passed to it using `$1`.

## Summary

- Functions are defined using the function name followed by parentheses `()` and then curly braces `{}`.
- The code is encapsulated within the curly braces.
- Functions are called using the function name.
- Functions can also accept parameters.
