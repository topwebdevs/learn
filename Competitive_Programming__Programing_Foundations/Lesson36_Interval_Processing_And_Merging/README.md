# Interval Processing and Merging

## Why it matters

Many problems give a list of intervals, such as meeting times, job durations, or ranges of coordinates, and ask for overlaps, total coverage, or free time. Sorting the intervals and merging them is the standard approach.

## Merging overlapping intervals

Sort by start. Then walk through the list, extending the current interval whenever the next one overlaps it:

```cpp
vector<pair<int, int>> iv = {{1, 3}, {2, 6}, {8, 10}, {15, 18}};
sort(iv.begin(), iv.end());

vector<pair<int, int>> merged;
for (auto [s, e] : iv) {
    if (!merged.empty() && s <= merged.back().second) {
        merged.back().second = max(merged.back().second, e);
    } else {
        merged.push_back({s, e});
    }
}
// merged: {1,6}, {8,10}, {15,18}
```

Whether `s <= end` or `s < end` counts as overlap depends on the problem. Check the statement: do touching intervals like `[1,3]` and `[3,5]` merge?

## Total covered length

After merging, add up `e - s` for each merged interval. This gives the total length covered, without counting overlaps twice.

## Finding free time

The gaps between merged intervals are the free time. For a day from `0` to `T`, the free time is the space before the first interval, between each pair, and after the last.

## Counting overlaps with events

Turn each interval into two events: `+1` at the start and `-1` at the end. Sort the events and sweep, keeping a running count. This answers "how many intervals are active at each point", and works well with the difference-array idea from lesson 23.

## Try it

Read `n` intervals `[s, e]` for a single day from `0` to `24`. Print the merged intervals and the total free time. Test with intervals that touch, such as `[1,3]` and `[3,5]`, and decide how they should be merged.
