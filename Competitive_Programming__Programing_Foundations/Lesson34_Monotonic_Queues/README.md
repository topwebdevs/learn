# Monotonic Queues

## Why it matters

A sliding window often needs its maximum or minimum. Recomputing it for each window costs O(k) per step. A monotonic deque keeps the window's maximum or minimum at the front, and updates it in amortized O(1) per element.

## The idea

Keep a deque of indices whose values are in decreasing order (for maximum). When a new element arrives:

1. Remove indices from the back whose values are smaller than or equal to the new value. They can never be the maximum again, because the new element is larger and newer.
2. Add the new index to the back.
3. Remove the front index if it has left the window.

The front of the deque is always the maximum of the current window.

## Sliding window maximum

```cpp
deque<int> dq;   // indices, values decreasing from front to back
vector<int> result;
for (int i = 0; i < n; i++) {
    while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back();
    dq.push_back(i);
    if (dq.front() <= i - k) dq.pop_front();   // out of the window
    if (i >= k - 1) result.push_back(a[dq.front()]);
}
```

Each index enters and leaves the deque at most once, so the whole run is O(n).

## Minimum

Flip the comparison: pop from the back while `a[dq.back()] >= a[i]`.

## Common mistakes

- Storing values instead of indices. You need indices to know when an element leaves the window.
- Checking the window boundary on the wrong side. Remove the front index only when it's outside the window.
- Forgetting that the first full window appears at `i = k - 1`.

## Try it

Given an array and `k`, print the minimum of every window of length `k`. Test with `k = 1` and `k = n`.
