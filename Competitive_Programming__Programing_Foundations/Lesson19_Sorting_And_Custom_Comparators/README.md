# Sorting and Custom Comparators

## Why it matters

Sorting is one of the most useful preprocessing steps in contests. Once data is sorted, many problems become simple scans or binary searches.

## Sorting with std::sort

```cpp
vector<int> v = {5, 2, 9, 1};
sort(v.begin(), v.end());           // ascending: 1 2 5 9
sort(v.rbegin(), v.rend());         // descending
```

`std::sort` runs in O(n log n) time.

## Sorting pairs and structs

Pairs sort by `first`, then `second`, automatically:

```cpp
vector<pair<int, int>> p = {{2, 5}, {1, 9}, {2, 1}};
sort(p.begin(), p.end());   // (1,9), (2,1), (2,5)
```

For other rules, write a comparator. It returns `true` when the first argument should come before the second:

```cpp
struct Student {
    string name;
    int score;
};

sort(students.begin(), students.end(), [](const Student &a, const Student &b) {
    if (a.score != b.score) return a.score > b.score;  // higher score first
    return a.name < b.name;                            // then by name
});
```

## Comparator rules

- A comparator must be a strict ordering. Using `<=` instead of `<` can crash `std::sort`.
- Break ties explicitly, so equal keys have a defined order.
- Use `stable_sort` if you need equal elements to keep their original order.

## Sorting as preparation

Many problems become easier after sorting. Pairs of equal values sit next to each other, and the smallest and largest values are at the ends. Sorting first is often the first step of the method.

## Try it

Read `n` students, each with a name and a score. Print them sorted by score descending, and by name ascending for equal scores.
