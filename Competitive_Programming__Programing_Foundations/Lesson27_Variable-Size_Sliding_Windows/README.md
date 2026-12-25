# Variable-Size Sliding Windows

## Why it matters

Many problems ask for the longest or shortest segment that meets a rule: no more than `k` distinct values, sum at least `S`, or all values within a limit. The window size changes, but both ends only move forward, so the work stays linear.

## The idea

Keep a window `[l, r]`. Extend `r` to add elements. When the window breaks the rule, move `l` forward until it's valid again. Record the best window after each step.

## Example: longest subarray with at most k distinct values

```cpp
map<int, int> cnt;
int l = 0, best = 0;
for (int r = 0; r < n; r++) {
    cnt[a[r]]++;
    while ((int)cnt.size() > k) {
        if (--cnt[a[l]] == 0) cnt.erase(a[l]);
        l++;
    }
    best = max(best, r - l + 1);
}
```

Each element enters the window once and leaves at most once.

## Example: shortest subarray with sum at least S

For positive values, shrink from the left while the sum stays at least `S`:

```cpp
long long sum = 0;
int l = 0, best = INT_MAX;
for (int r = 0; r < n; r++) {
    sum += a[r];
    while (sum >= S) {
        best = min(best, r - l + 1);
        sum -= a[l++];
    }
}
```

This shrinking step only works because the values are positive. With negative values, use prefix sums instead.

## What to track

- The window's sum, count, or a frequency map.
- The best answer, updated at the right point: after the window is valid for "longest", and inside the shrink loop for "shortest".

## Try it

Given an array of lowercase letters as integers, find the length of the longest contiguous segment with no repeated values.
