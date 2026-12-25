# Arithmetic and Logical Operators

## Why it matters

Most wrong answers in contests come from arithmetic details: integer division truncating, negative modulo results, or a condition that is almost right. Knowing exactly what each operator does prevents these mistakes.

## Arithmetic

```cpp
int a = 7, b = 2;
cout << a + b << "\n";   // 9
cout << a - b << "\n";   // 5
cout << a * b << "\n";   // 14
cout << a / b << "\n";   // 3  (integer division truncates)
cout << a % b << "\n";   // 1  (remainder)
```

Division between two integers discards the fraction. To get a decimal result, convert one operand: `(double)a / b`.

Modulo with negative numbers: in C++, `-7 % 3` is `-1`, not `2`. If you need a value always in `[0, m)`, write `((x % m) + m) % m`.

## Increment and compound assignment

```cpp
int x = 5;
x += 3;   // x is 8
x++;      // x is 9
++x;      // x is 10
```

Prefer `++i` in loops and `i++` when the old value is needed. In practice they behave the same in simple loops.

## Comparison and logic

```cpp
bool ok = (a > 0) && (b != 0);   // AND
bool any = (a == 1) || (b == 1); // OR
bool not_ok = !ok;               // NOT
```

`&&` and `||` are short-circuit: the right side runs only when needed. This lets `(b != 0) && (a / b > 2)` avoid dividing by zero.

Do not confuse `=` (assign) with `==` (compare). `if (x = 5)` compiles and always assigns.

## Try it

Given an integer `n`, print whether it is even, using `%`. Then print `n / 2` and `n % 2` for `n = -7` and compare with your expectations.
