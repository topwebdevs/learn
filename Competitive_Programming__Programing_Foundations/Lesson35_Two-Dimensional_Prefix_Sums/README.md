# Two-Dimensional Prefix Sums

## Why it matters

Grid problems often ask for the sum of values inside a rectangle, and the rectangles come in many queries. Two-dimensional prefix sums answer each rectangle query in constant time after one pass over the grid.

## The idea

Let `P[i][j]` be the sum of all cells `(r, c)` with `r < i` and `c < j`. Build it with inclusion-exclusion:

```cpp
// grid is rows x cols, 0-based
vector<vector<long long>> P(rows + 1, vector<long long>(cols + 1, 0));
for (int i = 0; i < rows; i++) {
    for (int j = 0; j < cols; j++) {
        P[i + 1][j + 1] = grid[i][j]
                        + P[i][j + 1]
                        + P[i + 1][j]
                        - P[i][j];
    }
}
```

Adding the top and left totals counts the overlap twice, so subtract it once.

## Querying a rectangle

For the rectangle from row `r1` to `r2` and column `c1` to `c2`, inclusive, 0-based:

```cpp
long long rectSum(int r1, int c1, int r2, int c2) {
    return P[r2 + 1][c2 + 1]
         - P[r1][c2 + 1]
         - P[r2 + 1][c1]
         + P[r1][c1];
}
```

The two subtractions remove the parts above and to the left, and the last addition restores the corner that was removed twice.

## Checking the formula

Use a 1×1 rectangle, and a rectangle that covers the whole grid. If `rectSum(0, 0, rows-1, cols-1)` doesn't match the total, the indices are off by one.

## Try it

Read an `r × c` grid and `q` queries. For each query, print the sum of the rectangle using the formula above. Test with a query that covers a single cell.
