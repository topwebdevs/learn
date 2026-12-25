# Coordinate Compression

## Why it matters

Values in a problem can be huge, such as `10⁹`, or sparse. You can't make an array indexed by those values. Coordinate compression replaces them with small indices `0, 1, 2, ...` that keep the same order, so the arrays and prefix sums you already know become usable.

## The steps

1. Copy the values into a list.
2. Sort the list and remove duplicates.
3. For each value, find its index in the sorted unique list with `lower_bound`.

```cpp
vector<int> vals = a;                  // a is the original data
sort(vals.begin(), vals.end());
vals.erase(unique(vals.begin(), vals.end()), vals.end());

vector<int> compressed(a.size());
for (int i = 0; i < (int)a.size(); i++) {
    compressed[i] = lower_bound(vals.begin(), vals.end(), a[i]) - vals.begin();
}
```

Now every value is in `[0, vals.size())`, and their relative order is unchanged.

## Why order is preserved

If `x < y` in the original values, then their compressed indices satisfy the same comparison. Problems that depend only on ordering, such as "how many values are smaller than x", still have the same answers.

## Compressing several arrays together

If you need to compare values across two arrays, combine them into one list before compressing. Otherwise the same value can get two different indices.

## Typical uses

- Frequency arrays on values up to `10⁹`.
- Fenwick or segment trees over large coordinates.
- Sweeps over points or interval endpoints.

## Try it

Given `n` values up to `10⁹`, compress them. Then print the compressed array, and check that the smallest original value gets index `0`.
