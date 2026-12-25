# Arrays and Vectors

## Why it matters

Most problems give you a list of values, and you have to store them, scan them, and sometimes change them. Vectors are the standard tool for this in C++.

## Fixed arrays

```cpp
int a[100];          // 100 ints, uninitialized
int b[5] = {1, 2, 3}; // the rest are zero
```

Fixed arrays are fast, but their size must be known at compile time and they don't check bounds. Writing past the end is undefined behavior.

## std::vector

```cpp
vector<int> v;              // empty
vector<int> w(n, 0);        // n zeros
v.push_back(7);             // add to the end
cout << v.size() << "\n";   // number of elements
cout << v[0] << "\n";       // first element, no bounds check
cout << v.at(0) << "\n";    // first element, throws if out of range
```

Use `size()` as the length. It returns an unsigned type, so compare it carefully with `int` values. A common pattern is `int n = v.size();`.

## Looping over a vector

```cpp
for (int x : v) {
    cout << x << " ";
}
```

If you need to change elements, use a reference: `for (int &x : v) x *= 2;`.

## Bounds and common mistakes

- Valid indices are `0` to `size() - 1`.
- `v.back()` is the last element. Calling it on an empty vector is undefined behavior.
- Initialize with a size when you know it: `vector<long long> dp(n + 1, 0);`.

## Try it

Read `n` and then `n` integers into a vector. Print the largest value and its index. Test with an input where the largest value appears twice, and decide which index your program should print.
