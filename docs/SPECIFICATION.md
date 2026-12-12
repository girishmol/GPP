# GPP Language Specification

**Specification Version:** 0.1  
**Created:** December 11, 2026  
**Status:** Initial Design Approved  
**Target Release:** GPP v1.0

## 1. Overview

GPP is a general-purpose, statically typed, interpreted programming language implemented from scratch in Python.

GPP combines readable syntax, structured programming, static type safety, flexible control structures, and minimal boilerplate.

Source files use the `.gpp` extension.

### Design Goals

- Readable and consistent syntax
- Static typing with optional type inference
- Predictable mathematical operations
- Flexible control structures
- Clear and informative error messages
- Minimal unnecessary boilerplate
- Support for procedural programming and recursion

## 2. Basic Syntax

Statements require semicolons. Code blocks are enclosed in curly braces. Indentation improves readability but does not determine program structure.

```cpp
let int x = 10;

if (x > 5) {
    print(x);
}
```

## 3. Data Types

| Type | Description | Example |
|---|---|---|
| `int` | Integer | 42 |
| `float` | Floating-point number | 3.14 |
| `string` | Text | "Hello" |
| `bool` | Boolean | True, False |

The `void` type represents functions that do not return a value.

## 4. Variables

### Explicit Typing

```cpp
let int age = 20;
let float price = 19.99;
let string name = "Girish";
let bool active = True;
```

### Type Inference

```cpp
let age = 20;
let price = 19.99;
let name = "Girish";
```

A variable's type is determined at declaration and remains fixed.

### Assignment

```cpp
let int x = 10;
x = 20;
```

### Uninitialized Variables

Explicitly typed variables may be declared without an initial value.

```cpp
let int x;
x = 10;
```

Accessing an uninitialized variable produces an error.

A declaration without both a type and an initial value is invalid.

### Constants

Constants are declared using `const` and cannot be reassigned.

```cpp
const float PI = 3.14159;
```

## 5. Type Conversion

Integer values may automatically convert to floating-point values.

Floating-point values cannot automatically convert to integers. Explicit conversion through a mathematical conversion function is required.

```cpp
let float a = 5;            # 5.0
let int b = 3.5;            # Type error
let int c = round(3.5);     # 4
let int d = trunc(3.5);     # 3
```

Incompatible type assignments produce type errors.

## 6. Arithmetic Operators

| Operator | Description |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Regular division |
| `//` | Integer division |
| `%` | Remainder |
| `^` | Exponentiation |

Regular division returns a floating-point result.

Integer division truncates toward zero.

The remainder operator follows truncating division semantics:

`a % b = a - (a // b) * b`

```cpp
print(7 / 2);       # 3.5
print(-7 / 2);      # -3.5
print(7 // 2);      # 3
print(-7 // 2);     # -3
print(7 % 2);       # 1
print(-7 % 2);      # -1
print(2 ^ 3);       # 8
```

Mixed integer and floating-point arithmetic supports numeric promotion.

Exponentiation is right-associative.

```cpp
print(2 ^ 3 ^ 2);   # 512
```

Division by zero produces an error.

## 7. Mathematical Functions

GPP supports the following built-in mathematical functions:

| Function | Behavior |
|---|---|
| `round(x)` | Round to the nearest integer, with ties away from zero |
| `floor(x)` | Round toward negative infinity |
| `ceil(x)` | Round toward positive infinity |
| `trunc(x)` | Truncate toward zero |

These functions return integers.

```cpp
print(round(3.5));     # 4
print(round(-3.5));    # -4

print(floor(3.5));     # 3
print(floor(-3.5));    # -4

print(ceil(3.5));      # 4
print(ceil(-3.5));     # -3

print(trunc(3.5));     # 3
print(trunc(-3.5));    # -3
```

## 8. Comparison and Logical Operators

### Comparison Operators

- `==` Equal
- `!=` Not equal
- `<` Less than
- `>` Greater than
- `<=` Less than or equal
- `>=` Greater than or equal

### Logical Operators

- `&&` Logical AND
- `||` Logical OR
- `!` Logical NOT

Boolean values are represented by `True` and `False`.

## 9. Assignment Operators

GPP supports assignment, increment, decrement, and compound assignment.

```cpp
let int x = 10;

x++;
x--;
x += 5;
x -= 3;
x *= 2;
x //= 2;
x %= 3;
```

Compound assignment must respect the variable's declared type.

For example, `/=` produces a floating-point result and therefore cannot directly assign that result to an integer variable.

Increment, decrement, and assignment are initially intended as statements.

## 10. Operator Precedence

From highest to lowest:

1. Grouping, function calls, and array indexing
2. Exponentiation
3. Unary operators
4. Multiplication, division, integer division, and remainder
5. Addition and subtraction
6. Relational comparisons
7. Equality comparisons
8. Logical AND
9. Logical OR
10. Assignment

## 11. Conditional Statements

```cpp
let int score = 85;

if (score >= 90) {
    print("Excellent");
} else if (score >= 70) {
    print("Good");
} else {
    print("Keep practicing");
}
```

## 12. Loops

### While Loops

```cpp
let int i = 0;

while (i < 5) {
    print(i);
    i++;
}
```

### Exclusive Ranges

```cpp
for i in 0..5 {
    print(i);
}
```

Output: 0, 1, 2, 3, 4

### Inclusive Ranges

```cpp
for i in 0..=5 {
    print(i);
}
```

Output: 0, 1, 2, 3, 4, 5

Inclusive ranges include the ending value if reached.

### Custom Loop Steps

The default step is an additive increment of one.

GPP supports additive, subtractive, multiplicative, and divisive steps.

```cpp
for i in 0..10 step 2 {
    print(i);
}

for i in 10..0 step -2 {
    print(i);
}

for i in 1..100 step * 2 {
    print(i);
}

for i in 100..1 step / 2 {
    print(i);
}
```

Division-based loops use floating-point iteration variables to preserve fractional values.

Invalid steps and non-progressing loops require appropriate error handling.

### Array Iteration

```cpp
let int[] numbers = [10, 20, 30];

for number in numbers {
    print(number);
}
```

## 13. Functions

Functions are declared using the `fn` keyword, followed by a return type, function name, and parameter list.

```cpp
fn int add(int a, int b) {
    return a + b;
}

let int result = add(5, 3);
```

### Void Functions

```cpp
fn void greet(string name) {
    print("Hello", name);
}
```

### Recursion

Functions may call themselves.

```cpp
fn int factorial(int n) {
    if (n <= 1) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

## 14. Variable Scope

GPP uses block scope.

Variables declared inside a block are accessible within that block and its nested blocks.

```cpp
if (True) {
    let int x = 10;
    print(x);
}

# x is not accessible here.
```

Functions have their own local scope.

## 15. Arrays

Arrays contain elements of a consistent declared or inferred type.

```cpp
let int[] numbers = [10, 20, 30];
```

### Indexing

Arrays use zero-based indexing.

```cpp
print(numbers[0]);
numbers[1] = 50;
```

### Array Length

```cpp
print(len(numbers));
```

Invalid array indices produce errors.

## 16. Strings

Strings are enclosed in double quotation marks.

String concatenation is supported using `+`.

```cpp
let string first = "Hello";
let string second = "World";

let string message = first + " " + second;
```

String interpolation is not included in the initial release.

## 17. Input and Output

### Output

The built-in `print()` function accepts multiple comma-separated arguments.

Arguments are displayed with spaces between them, followed by a newline.

```cpp
let string name = "Girish";
let int age = 20;

print("Hello", name, "you are", age, "years old");
```

Output:

```text
Hello Girish you are 20 years old
```

### Input

The built-in `read()` function accepts user input.

```cpp
let string name = read("Enter your name: ");
```

Numeric input conversion rules will be finalized during implementation.

## 18. Comments

Single-line comments begin with `#`.

```cpp
# This is a comment
```

Multiline comments use `/*` and `*/`.

```cpp
/*
    This is a multiline comment.
*/
```

## 19. Program Entry Point

GPP supports an optional `main()` function.

### Without Main

Top-level executable statements run directly.

```cpp
let int x = 10;
print(x);
```

### With Main

When a `main()` function exists, global variable, constant, and function declarations are permitted, but other top-level executable statements are prohibited.

Execution begins with the main function after global initialization.

```cpp
const int LIMIT = 5;

fn void main() {
    for i in 0..LIMIT {
        print(i);
    }
}
```

## 20. Error Handling

GPP aims to provide meaningful errors for:

- Invalid characters
- Invalid syntax
- Incompatible types
- Undefined variables
- Uninitialized variables
- Constant reassignment
- Incorrect function arguments
- Division by zero
- Invalid array indices
- Invalid loop steps

Errors should include source location information whenever possible.

## 21. Implementation Architecture

GPP will be implemented using the following components:

1. Lexer — converts source code into tokens.
2. Parser — converts tokens into an abstract syntax tree.
3. Semantic analyzer — validates types, declarations, and scope before execution.
4. Interpreter — executes the validated abstract syntax tree.
5. Command-line interface — loads and executes `.gpp` files.

## 22. Testing

Automated tests will verify lexical analysis, parsing, semantic analysis, interpretation, and error handling.

New features must be tested before being considered complete.

## 23. Outstanding Implementation Details

The following details will be finalized during development:

- Formal grammar
- Numeric input conversion
- Array resizing and empty-array inference
- Array index restrictions
- Detailed function entry-point restrictions
- Numeric limits and precision
- Exponentiation result types and domain restrictions
- Detailed string escape rules
- Additional built-in functions
- Loop step validation and termination rules

This specification is a living document and will evolve alongside the implementation.