# Sets and Multisets

## Why it matters

Many problems need to keep a collection of distinct values, check membership quickly, or find the nearest value to a query. A set keeps its elements sorted and unique. A multiset keeps repeats too.

## set

```cpp
set<int> s;
s.insert(5);
s.insert(5);          // no effect: already present
s.insert(2);
cout << s.size() << "\n";    // 2
cout << s.count(5) << "\n";  // 1
s.erase(2);
```

Elements are always in sorted order, so iteration visits them from smallest to largest.

## Finding neighbors

```cpp
auto it = s.lower_bound(x);   // first element >= x
if (it != s.end()) cout << *it << "\n";

if (it != s.begin()) {
    auto prev = prev(it);     // largest element < x
    cout << *prev << "\n";
}
```

This is how you find the closest value to `x` in O(log n) time.

## multiset

```cpp
multiset<int> ms = {3, 3, 5};
cout << ms.count(3) << "\n";  // 2
ms.erase(ms.find(3));         // removes one copy of 3
```

Use `erase(ms.find(x))` to remove one occurrence. `erase(x)` removes all of them.

## unordered_set

`unordered_set` checks membership in average O(1) time, but has no order and can be slow with adversarial inputs. Use `set` when you need order or neighbors.

## Try it

Read `n` integers and `q` queries. For each query `x`, print the closest value in the set to `x`, breaking ties by the smaller value.
