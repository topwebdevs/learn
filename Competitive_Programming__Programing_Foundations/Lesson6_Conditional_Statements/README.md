# Conditional Statements

## Why it matters

Almost every problem asks your program to choose between cases. Writing those cases clearly, and covering every one, is what separates a solution that passes the samples from one that passes the hidden tests.

## if, else if, else

```cpp
int score;
cin >> score;

if (score >= 90) {
    cout << "A\n";
} else if (score >= 80) {
    cout << "B\n";
} else {
    cout << "C or lower\n";
}
```

The conditions are checked in order, and only the first true branch runs. Put the most specific conditions first.

## Checking ranges

Write range checks the way they read:

```cpp
if (1 <= x && x <= 100) {
    // x is in range
}
```

Do not write `if (1 <= x <= 100)`. In C++ it compares `1 <= x` (a `bool`) with `100`, which is not what you want.

## switch

`switch` is useful when you compare one integer or character against fixed values:

```cpp
char op;
cin >> op;
switch (op) {
    case '+': cout << "add\n"; break;
    case '-': cout << "subtract\n"; break;
    default:  cout << "other\n"; break;
}
```

Do not forget `break`. Without it, execution falls through into the next case.

## Edge cases

Before you submit, ask: what happens with zero, a negative number, the smallest and largest allowed values, and an empty input? Most wrong answers hide in these cases.

## Try it

Read an integer `year` and print whether it is a leap year. A year is a leap year if it is divisible by 4, except years divisible by 100 unless they are also divisible by 400. Test with 1900, 2000, 2024, and 2025.
