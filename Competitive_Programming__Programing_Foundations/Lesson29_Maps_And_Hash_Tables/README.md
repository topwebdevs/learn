# Maps and Hash Tables

## Why it matters

A map associates keys with values, such as a name with a score, or a value with how often it appears. Maps are used in almost every contest, often to count, group, or remember past results.

## std::map

```cpp
map<string, int> score;
score["alice"] = 90;
score["bob"] += 5;       // creates "bob" with 0, then adds 5
cout << score["alice"] << "\n";
```

`map` stores keys in sorted order in a balanced tree. Operations take O(log n).

Be careful: `m[key]` creates the key with a default value if it's missing. To check without creating it, use `find` or `count`:

```cpp
if (score.count("carol")) { /* present */ }
auto it = score.find("carol");
if (it != score.end()) { /* present */ }
```

## Iterating

```cpp
for (auto &[key, value] : score) {
    cout << key << " " << value << "\n";
}
```

Keys come out in sorted order.

## std::unordered_map

`unordered_map` uses a hash table and has average O(1) operations. It doesn't keep order.

Avoid it for problems where an adversary could craft keys to cause many collisions, or use a custom hash. When in doubt, `map` is safe and fast enough for most limits.

## Typical patterns

- Count occurrences: `freq[x]++`.
- Group items: `groups[key].push_back(item)`.
- Remember answers: store a computed value for each key so you don't repeat work.
- Prefix sums with counts: store how many times each prefix sum has appeared.

## Try it

Read `n` words. Print each distinct word with how many times it appears, sorted by word, using a `map`.
