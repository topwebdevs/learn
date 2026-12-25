# Brute Force and Exhaustive Search

## Why it matters

Brute force means checking every possibility. It's often the first correct solution you write, and sometimes it's the intended one when the limits are small. Knowing when it works, and how to make it smarter, is an important skill.

## A simple example

Problem: find two numbers in an array that add up to a target.

```cpp
bool found = false;
for (int i = 0; i < n && !found; i++) {
    for (int j = i + 1; j < n; j++) {
        if (a[i] + a[j] == target) {
            found = true;
            break;
        }
    }
}
```

This is O(n²). It's fine for n up to about 5000.

## Generating all candidates

For small problems you can enumerate subsets with a bitmask:

```cpp
for (int mask = 0; mask < (1 << n); mask++) {
    // bit i of mask means item i is chosen
    for (int i = 0; i < n; i++) {
        if (mask & (1 << i)) {
            // item i is in this subset
        }
    }
}
```

With n up to about 20, this runs about a million subsets.

## Pruning

Pruning stops a search early when a branch cannot lead to a valid answer:

- Stop when the running total already exceeds a limit.
- Skip choices that can't improve the best answer found so far.
- Keep sorted data so you can stop scanning once values are too large.

Pruning doesn't change the worst case, but it can make the search fast in practice.

## When to stop

If the limits are large, brute force won't pass. Use it to get a correct answer first, then look for a method that removes repeated work. This is the same path shown in lesson 13.

## Try it

Given an array of up to 2000 numbers, count the pairs `(i, j)` with `i < j` and `a[i] + a[j]` divisible by 7. Write the O(n²) version. Then describe how you would reduce it using counts of remainders.
