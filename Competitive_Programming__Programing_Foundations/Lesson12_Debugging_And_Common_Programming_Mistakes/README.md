# Debugging and Common Programming Mistakes

## Why it matters

In a contest you can't step through the judge's tests, so you have to find bugs yourself, fast. A reliable debugging habit saves more time than any clever trick.

## Test small first

Write a tiny input that you can solve by hand, such as `n = 1` or an array with two elements. Compare your program's output with your hand answer. Most bugs show up on small cases.

## Print debugging

```cpp
cerr << "i=" << i << " sum=" << sum << "\n";
```

Print to `cerr`, not `cout`, so debug lines don't mix with your answer. Remove or disable them before submitting.

## Use sanitizers and warnings

```bash
g++ -std=c++17 -g -O0 -Wall -Wextra -fsanitize=address,undefined -o sol sol.cpp
./sol < input.txt
```

The address and undefined-behavior sanitizers report out-of-bounds access, signed overflow, and uninitialized reads with the exact line number.

## Common mistakes

- **Off-by-one errors**: loop bounds and indices, especially `<` versus `<=`.
- **Integer overflow**: multiplying two `int` values. Use `long long`.
- **Uninitialized variables**: always set starting values, such as sums to `0` and maxima to a very small value.
- **Reading the wrong input shape**: a missing line or an extra blank line.
- **Empty containers**: calling `back()` or `front()` on an empty vector.
- **Using `=` instead of `==`** in conditions.
- **Forgetting to reset** global or reused arrays between test cases.

## A checklist before submitting

1. Does the sample output match exactly, including spaces and newlines?
2. Are the smallest and largest allowed inputs handled?
3. Is any product or sum able to exceed `int`?
4. Are all debug lines removed?

## Try it

Take a program that you wrote earlier in this course and deliberately introduce an off-by-one error in one loop. Use a small input to find the bug, then fix it.
