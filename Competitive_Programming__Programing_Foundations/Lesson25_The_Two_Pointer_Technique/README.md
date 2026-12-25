# The Two-Pointer Technique

## Why it matters

Checking every pair of elements is O(n²). When the data is sorted, or the question has a monotonic structure, two pointers that move in one direction each can solve the same problem in O(n).

## The idea

Place one pointer at the start and one at the end, or both at the start. Move them based on the current state, and never move backward. Each pointer moves at most n times, so the total work is linear.

## Example: pair with a target sum

In a sorted array, find whether two elements add up to `target`:

```cpp
int i = 0, j = n - 1;
bool found = false;
while (i < j) {
    long long s = a[i] + a[j];
    if (s == target) { found = true; break; }
    if (s < target) i++;   // need a larger sum
    else j--;              // need a smaller sum
}
```

Moving `i` up increases the sum, and moving `j` down decreases it. Each step rules out one side safely.

## Example: longest run with at most k distinct values

Keep a window `[l, r)`. Extend `r` each step, and move `l` forward while the window is invalid. Lesson 27 covers this in detail.

## When it applies

- The array is sorted, or sorting it doesn't break the problem.
- Moving one pointer forward never makes a previous answer invalid.
- You need pairs, triples built from pairs, or the best window.

## Try it

Given a sorted array and `target`, count the pairs `(i, j)` with `i < j` and `a[i] + a[j] == target`. Use two pointers, and be careful with equal values, which need special handling.
