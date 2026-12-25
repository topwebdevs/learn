# Queues and Deques

## Why it matters

A queue returns the oldest item first. This first-in, first-out order drives breadth-first search, simulations of waiting lines, and processing events in the order they arrive.

## queue

```cpp
queue<int> q;
q.push(4);
q.push(9);
cout << q.front() << "\n";  // 4
q.pop();                    // removes 4
cout << q.front() << "\n";  // 9
```

`front()` and `pop()` on an empty queue are undefined behavior. Check `empty()` first.

## Breadth-first search

Queues are the core of BFS, which finds the shortest number of steps in an unweighted graph or grid:

```cpp
queue<pair<int, int>> q;
vector<vector<int>> dist(rows, vector<int>(cols, -1));
dist[sr][sc] = 0;
q.push({sr, sc});

while (!q.empty()) {
    auto [r, c] = q.front(); q.pop();
    // visit neighbors (nr, nc) that are unvisited and open:
    // dist[nr][nc] = dist[r][c] + 1; q.push({nr, nc});
}
```

Mark a cell as visited when you push it, not when you pop it, so it isn't queued twice.

## deque

A deque (double-ended queue) adds and removes items at both ends in O(1):

```cpp
deque<int> dq;
dq.push_back(1);
dq.push_front(0);
cout << dq.front() << " " << dq.back() << "\n";  // 0 1
dq.pop_front();
dq.pop_back();
```

Deques are the building block for monotonic queues in lesson 34.

## Try it

Given a grid of `.` (open) and `#` (wall), and a start and end cell, print the fewest steps needed to walk from start to end, moving up, down, left, or right. Print `-1` if it's impossible.
