# Priority Queues and Heaps

## Why it matters

Many greedy and scheduling problems need the smallest or largest item quickly, while items keep arriving or leaving. A priority queue gives you that item in O(log n) per operation.

## Max-heap by default

```cpp
priority_queue<int> pq;   // largest element on top
pq.push(3);
pq.push(10);
pq.push(5);
cout << pq.top() << "\n";  // 10
pq.pop();                  // removes 10
```

## Min-heap

Use `greater` to get the smallest element on top:

```cpp
priority_queue<int, vector<int>, greater<int>> minPq;
minPq.push(3);
minPq.push(10);
cout << minPq.top() << "\n";  // 3
```

For pairs, the default ordering uses `first`, then `second`. Min-heaps of pairs are common in shortest-path code:

```cpp
priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> pq;
pq.push({0, source});
```

## Keeping the k largest

To keep only the `k` largest values seen so far, use a min-heap of size `k`:

```cpp
priority_queue<int, vector<int>, greater<int>> top;
for (int x : a) {
    top.push(x);
    if ((int)top.size() > k) top.pop();  // drop the smallest
}
// top holds the k largest values
```

This takes O(n log k) time.

## Heaps and sorting

A heap doesn't keep all items in order. It only guarantees the top item. If you need all items in order, sort instead.

## Try it

Read `n` tasks, each with a duration. Repeatedly take the two shortest durations, add them, and push the sum back. Print the total cost of all sums. This is the Huffman-style merging problem, a classic use of a min-heap.
