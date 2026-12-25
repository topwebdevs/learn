# Fixed-Size Sliding Windows

## Why it matters

Many problems ask about every block of `k` consecutive elements: the maximum, the sum, or whether a condition holds. Recomputing each block from scratch is O(nk). A sliding window updates the answer in constant time per step, for O(n) total.

## The idea

Compute the answer for the first window. Then, to move the window one step right, add the new element on the right and remove the one that left on the left.

```cpp
long long windowSum = 0;
for (int i = 0; i < k; i++) windowSum += a[i];
long long best = windowSum;

for (int i = k; i < n; i++) {
    windowSum += a[i];        // element entering on the right
    windowSum -= a[i - k];    // element leaving on the left
    best = max(best, windowSum);
}
```

## Off-by-one check

The window for `i` covers indices `i - k + 1` to `i`. The element leaving is `a[i - k]`. Check this with `n = 5`, `k = 2` before trusting the loop.

## Windows with a maximum

Maximum over a window is harder than a sum, because you can't subtract the leaving element from a max. For fixed-size windows, use a monotonic deque. Lesson 34 covers this.

## Try it

Read an array and `k`. Print the maximum sum of any `k` consecutive elements. Test with `k = n`, and with `k = 1`.
