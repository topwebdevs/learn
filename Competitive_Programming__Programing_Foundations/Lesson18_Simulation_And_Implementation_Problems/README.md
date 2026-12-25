# Simulation and Implementation Problems

## Why it matters

Some problems describe a process with many rules: a game, a grid that changes each step, a queue of events, or a schedule. The idea is simple, but the code is long, and most mistakes come from small details. Careful implementation is the skill being tested.

## Simulate step by step

Follow the rules exactly, one step at a time:

```cpp
// Example: move a robot on a grid for k steps
int x = 0, y = 0;
for (int step = 0; step < k; step++) {
    if (dir == 'R') x++;
    else if (dir == 'L') x--;
    else if (dir == 'U') y++;
    else if (dir == 'D') y--;
}
```

Write the code to match the statement word for word. Don't add shortcuts that the statement doesn't justify.

## Keep the code readable

- Name variables after the things in the problem: `robotX`, `queueLength`.
- Put each rule in its own small function.
- Use constants for directions and sizes, such as `dx[] = {1, -1, 0, 0}`.

Clear code is easier to check against the statement, and easier to fix when a case fails.

## Watch the boundaries

Grid problems often need bounds checks:

```cpp
int dx[] = {1, -1, 0, 0};
int dy[] = {0, 0, 1, -1};
for (int d = 0; d < 4; d++) {
    int nx = r + dx[d], ny = c + dy[d];
    if (nx < 0 || nx >= rows || ny < 0 || ny >= cols) continue;
    // use grid[nx][ny]
}
```

Check the bounds before reading the grid.

## Simulate the sample by hand

Before you trust a simulation, trace the sample input on paper, one step at a time, and compare the state after each step with your code's output.

## Try it

Write a program that reads `n` and simulates a spiral: start at the top-left of an `n × n` grid, fill it with numbers `1..n*n` moving right, then down, then left, then up, turning when you hit the edge or a filled cell. Print the grid.
