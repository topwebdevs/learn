# Variables, Data Types, and Constants

## Why it matters

Choosing the right integer type prevents silent overflow, a common cause of wrong answers. Many contest problems need values larger than a 32-bit `int` can hold.

## Integer types

| Type | Typical range | Notes |
|---|---|---|
| `int` | about ±2.1 × 10⁹ | 32-bit |
| `long long` | about ±9.2 × 10¹⁸ | 64-bit, use it when results may be large |
| `unsigned int` | 0 to about 4.2 × 10⁹ | Careful with subtraction below zero |

Products of two `int` values can overflow even when the result is stored in a `long long`:

```cpp
int a = 100000, b = 100000;
long long wrong = a * b;        // overflow happens before the assignment
long long right = 1LL * a * b;  // multiply as long long from the start
```

## Declaring variables

```cpp
int n;                 // uninitialized: contains garbage
int count = 0;         // always initialize
long long total = 0;
double average = 0.0;
char letter = 'A';
bool found = false;
```

Always initialize variables. Reading an uninitialized variable is undefined behavior.

## Constants

```cpp
const int MOD = 1000000007;
constexpr int MAX_N = 200000;
```

Use `constexpr` for sizes known at compile time. It keeps magic numbers out of your code.

## Try it

Write a program that reads two numbers up to 10⁹ and prints their product. Test it with `1000000000 1000000000`, first with plain `int` and then with `long long`, and compare the results.
