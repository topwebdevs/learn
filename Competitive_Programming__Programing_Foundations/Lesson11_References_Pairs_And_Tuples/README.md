# References, Pairs, and Tuples

## Why it matters

Many problems attach two or three pieces of data to each item: a value and its index, a name and a score, a start time and an end time. Pairs and tuples keep those values together, and references let you work with them without copying.

## References

A reference is another name for an existing variable:

```cpp
int x = 5;
int &alias = x;
alias = 10;     // x is now 10
```

References are useful in loops to avoid copies and to change elements:

```cpp
for (auto &x : v) {
    x *= 2;     // doubles every element of v
}
```

Use `const auto &` when you only read the element of a large object.

## std::pair

```cpp
pair<int, int> p = {3, 7};
cout << p.first << " " << p.second << "\n";

vector<pair<int, int>> items;
items.push_back({5, 2});
```

Pairs compare by `first`, then by `second`, so sorting a vector of pairs works without extra code.

## std::tuple

```cpp
tuple<int, string, int> t = {1, "alice", 90};
cout << get<1>(t) << "\n";   // "alice"
```

Tuples hold any fixed number of values. For three or more fields, a small `struct` often reads better than a tuple.

## Structured bindings (C++17)

```cpp
for (auto [value, index] : items) {
    cout << value << " at " << index << "\n";
}
```

This unpacks a pair or tuple into named variables.

## Try it

Read `n` pairs of integers `(value, id)`. Sort them so the largest value comes first, and break ties by smaller `id`. Use a custom comparator or sort with negated values, and explain which approach you chose.
