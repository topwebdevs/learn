# For Loops and While Loops

## Why it matters

Loops are how solutions process every element of the input. Most bugs in loops are off-by-one errors: running one step too many or too few.

## The for loop

```cpp
for (int i = 0; i < n; i++) {
    cout << i << "\n";   // prints 0 to n-1
}
```

Use the half-open form `i < n` with indices from `0` to `n - 1`. It matches how arrays and vectors work. To include `n` itself, write `i <= n`, and only do that on purpose.

Count down with:

```cpp
for (int i = n - 1; i >= 0; i--) {
    // i goes from n-1 down to 0
}
```

## The while loop

Use `while` when you don't know the number of steps in advance:

```cpp
int x = 1000;
int steps = 0;
while (x > 1) {
    x /= 2;
    steps++;
}
// steps is about log2(1000), which is 9
```

Make sure each pass moves toward the stop condition. A loop that never changes its variable runs forever.

## do-while

`do { ... } while (cond);` runs the body at least once. It is less common, but useful for "read until something" logic.

## Breaking and continuing

```cpp
for (int i = 0; i < n; i++) {
    if (a[i] < 0) continue;  // skip this element
    if (a[i] == target) break; // stop the loop entirely
}
```

## Try it

Read `n` and print every number from 1 to `n` that is divisible by 3, using a `for` loop. Then write the same program with a `while` loop and check that the output matches.
