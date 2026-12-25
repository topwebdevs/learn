# Prefix and Suffix Sums

## Why it matters

Adding up a range of numbers one by one is slow when there are many queries. Prefix sums let you answer any range sum in constant time after one linear pass.

## The idea

Let `pre[i]` be the sum of the first `i` elements. Then the sum of elements from index `l` to `r` (0-based, inclusive) is `pre[r + 1] - pre[l]`.

```cpp
int n;
cin >> n;
vector<long long> a(n);
for (auto &x : a) cin >> x;

vector<long long> pre(n + 1, 0);
for (int i = 0; i < n; i++) {
    pre[i + 1] = pre[i] + a[i];
}

// sum of a[l..r]
long long rangeSum(int l, int r) {
    return pre[r + 1] - pre[l];
}
```

The `n + 1` size and the `r + 1` index are where most mistakes happen. Check them with a small example.

## Suffix sums

A suffix sum adds from the end. It's the same idea in reverse:

```cpp
vector<long long> suf(n + 2, 0);
for (int i = n - 1; i >= 0; i--) {
    suf[i] = suf[i + 1] + a[i];
}
```

Use suffix sums when a question is about "everything from here to the end".

## Using prefix sums in solutions

- Count subarrays with a given sum by storing prefix sums in a map.
- Check whether a split point gives equal left and right sums.
- Answer many range queries efficiently.

## Try it

Read an array and `q` queries `(l, r)`, 1-based. For each query print the sum of `a[l..r]`. Test with a query where `l = r`, and one where `l = 1`.
