# Space Complexity and Memory Constraints

## Why it matters

Problems set a memory limit, often 256 MB. A solution that uses too much memory fails even if it's fast. Estimating memory before you code prevents this.

## Estimating memory

Multiply the number of elements by the size of each element:

| Data | Size of one element | For 10⁶ elements |
|---|---|---|
| `int` | 4 bytes | 4 MB |
| `long long` | 8 bytes | 8 MB |
| `pair<int,int>` | 8 bytes | 8 MB |
| `bool` in `vector<bool>` | 1 bit | 0.125 MB |

A 2D array `int a[5000][5000]` holds 25 million ints, which is about 100 MB. That may fit or may not, depending on the limit.

## Vectors and overhead

```cpp
vector<int> v(1000000);   // about 4 MB of data
```

A vector reserves its elements in one block. Containers such as `map` and `set` use more memory per element because each node stores pointers.

## Reducing memory

- Store only what you need. Use `int` instead of `long long` if the values fit.
- Reuse one array across test cases instead of allocating new ones.
- Use a rolling array when a row depends only on the previous row.
- Avoid storing a full table when you only need one row or one answer.

## Time and space together

Space limits often come with time limits. A method that uses O(n²) memory is usually too large for n around 10⁵, even if its running time were acceptable.

## Try it

For a problem with `n = 2 × 10⁵` and a 256 MB limit, decide whether you can store a `long long` array, a `pair<int,int>` array, and a `map<int,int>` with `n` entries. Explain your reasoning.
