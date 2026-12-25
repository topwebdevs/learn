# Linear Search and Binary Search

## Why it matters

Finding a value in an array is a basic step in many solutions. Linear search checks one item at a time. Binary search uses sorted data to cut the search range in half at each step, which is much faster for large inputs.

## Linear search

```cpp
bool contains(const vector<int> &v, int target) {
    for (int x : v) {
        if (x == target) return true;
    }
    return false;
}
```

This takes O(n) time. It works on unsorted data.

## Binary search on a sorted array

The idea: look at the middle element. If it's the target, stop. If the target is smaller, search the left half. If it's larger, search the right half.

```cpp
int lo = 0, hi = (int)v.size() - 1;
bool found = false;
while (lo <= hi) {
    int mid = lo + (hi - lo) / 2;   // avoids overflow of lo + hi
    if (v[mid] == target) { found = true; break; }
    if (v[mid] < target) lo = mid + 1;
    else hi = mid - 1;
}
```

Each step halves the range, so it takes O(log n) steps.

## Using the standard library

```cpp
// v must be sorted
auto it = lower_bound(v.begin(), v.end(), target);  // first element >= target
auto jt = upper_bound(v.begin(), v.end(), target);  // first element > target
int countEqual = jt - it;
bool present = (it != v.end() && *it == target);
```

`lower_bound` and `upper_bound` are the usual tools. Subtracting iterators gives an index or a count.

## Binary search on answers

Many problems ask for the smallest value that works. If "works" is monotonic (once true, always true), you can binary search over the answer. This is a common and powerful pattern.

## Try it

Given a sorted array and `q` queries, print for each value `x` how many elements are less than `x`, using `lower_bound`.
