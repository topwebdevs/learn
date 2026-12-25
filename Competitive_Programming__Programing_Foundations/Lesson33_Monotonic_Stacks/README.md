# Monotonic Stacks

## Why it matters

A common question is: for each element, find the nearest element to its left or right that is larger or smaller. Checking all pairs is O(n²). A monotonic stack answers all of them in O(n).

## The idea

Keep a stack whose values are always in increasing (or decreasing) order from bottom to top. When a new element breaks that order, pop the elements it beats. The new element is the answer for each popped element.

## Example: next greater element

For each index, find the index of the next element to its right that is greater:

```cpp
vector<int> nextGreater(n, -1);
stack<int> st;   // stores indices; values decrease from bottom to top
for (int i = 0; i < n; i++) {
    while (!st.empty() && a[st.top()] < a[i]) {
        nextGreater[st.top()] = i;   // a[i] is the next greater
        st.pop();
    }
    st.push(i);
}
// indices left in the stack have no next greater: they keep -1
```

Each index is pushed and popped once, so the total time is O(n).

## Example: largest rectangle in a histogram

For each bar, find how far it extends left and right while staying at least as tall. Using a monotonic stack gives the left and right boundaries in one pass each, and the rectangle area follows directly.

## Check your boundaries

Decide whether to use `<` or `<=` based on whether equal values should count as "greater". Write the rule in your notes before coding. Getting this wrong with duplicates is a common bug.

## Try it

For an array of `n` values, print for each index the number of days until a larger value appears, or `0` if none does. Test with equal values, such as `[2, 2, 3]`.
