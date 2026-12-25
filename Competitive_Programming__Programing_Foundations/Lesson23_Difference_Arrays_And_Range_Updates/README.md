# Difference Arrays and Range Updates

## Why it matters

If you add a value to every element in a range, doing it one element at a time is slow when there are many updates. A difference array applies each update in constant time and rebuilds the final values in one pass.

## The idea

The difference array `d` stores how each element differs from the one before it. To add `x` to every element from `l` to `r` (0-based, inclusive):

```cpp
d[l] += x;
d[r + 1] -= x;   // cancels the addition after r
```

After all updates, take prefix sums of `d` to get the final array.

## Example

```cpp
int n, q;
cin >> n >> q;
vector<long long> d(n + 1, 0);

for (int i = 0; i < q; i++) {
    int l, r;
    long long x;
    cin >> l >> r >> x;   // 0-based, inclusive
    d[l] += x;
    d[r + 1] -= x;
}

vector<long long> a(n);
long long running = 0;
for (int i = 0; i < n; i++) {
    running += d[i];
    a[i] = running;
}
```

The array `d` has size `n + 1` so that `r + 1 = n` is a valid index.

## Why it works

Each update creates a jump at `l` and an opposite jump at `r + 1`. The running sum carries the added value across the range and drops it at the end.

## Common uses

- Many range additions, then one final pass.
- Counting how many intervals cover each point.
- Sweeping over events that start and end at certain positions.

## Try it

Start with an array of zeros of length `n`. Apply the updates `(0, 2, 5)`, `(1, 4, -2)`, and `(3, 3, 7)`, then print the final array. Check it by hand.
