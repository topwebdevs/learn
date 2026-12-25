# Time Complexity and Big-O Notation

## Why it matters

A solution can be correct and still fail because it's too slow. Big-O notation lets you estimate running time before you write the code, so you choose a method that fits the limits.

## What Big-O means

Big-O describes how the number of operations grows as the input grows. It ignores constant factors and small terms.

| Complexity | Name | Example | Rough limit for n |
|---|---|---|---|
| O(1) | constant | reading an array element | any |
| O(log n) | logarithmic | binary search | very large |
| O(n) | linear | one pass over an array | about 10⁸ |
| O(n log n) | linearithmic | sorting | about 10⁶ to 10⁷ |
| O(n²) | quadratic | comparing all pairs | about 10⁴ |
| O(2ⁿ) | exponential | trying all subsets | about 20 |

These numbers are rough. A simple loop runs about 10⁸ to 10⁹ simple operations in a couple of seconds, depending on the judge.

## Counting operations

```cpp
for (int i = 0; i < n; i++) {        // runs n times
    for (int j = 0; j < n; j++) {    // runs n times for each i
        total++;                     // n * n = n² total
    }
}
```

Two nested loops over `n` give O(n²). A loop that halves its range each time, such as binary search, gives O(log n).

## Estimate before you code

If `n = 200000` and your method is O(n²), that is about 4 × 10¹⁰ operations, which is too slow. An O(n log n) method is about 3.5 × 10⁶ and easily fits.

## Try it

For each code shape (a single loop, two nested loops, a loop that halves `n`), write its Big-O. Then, for `n = 10⁵`, estimate whether an O(n²) solution would pass.
