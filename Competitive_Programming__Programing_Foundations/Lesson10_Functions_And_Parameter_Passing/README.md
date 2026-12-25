# Functions and Parameter Passing

## Why it matters

Splitting a solution into functions keeps it readable and easier to test. Knowing how parameters are passed also prevents a common bug: changing a copy when you meant to change the original.

## Writing a function

```cpp
long long square(long long x) {
    return x * x;
}
```

Declare the return type, the name, and each parameter with its type.

## Pass by value

```cpp
void addOne(int x) {
    x++;   // changes only the local copy
}
```

Calling `addOne(n)` leaves `n` unchanged. Passing by value copies the argument, which is fine for small types like `int` and `long long`.

## Pass by reference

```cpp
void addOne(int &x) {
    x++;   // changes the caller's variable
}
```

Use `&` when a function must change its argument, or when copying would be expensive.

## Pass by const reference

For large objects that you only read, such as a `vector` or `string`:

```cpp
long long sum(const vector<long long> &v) {
    long long total = 0;
    for (long long x : v) total += x;
    return total;
}
```

This avoids copying the vector and prevents accidental changes.

## Returning values

A function can return one value directly. To return several values, see the next lesson on pairs and tuples, or pass results back by reference.

## Try it

Write a function `int gcdOf(int a, int b)` that uses recursion or a loop to find the greatest common divisor. Write a second function that takes a `vector<int>&` and sorts it in place with `sort`. Call both from `main`.
