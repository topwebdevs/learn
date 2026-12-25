# Frequency Arrays and Counting

## Why it matters

Many problems ask how often something occurs, or how many items fall into a range. A frequency array answers these questions in constant time per query after one pass over the data.

## Counting small values

When values are small, use an array indexed by value:

```cpp
const int MAXV = 1000;
vector<int> freq(MAXV + 1, 0);
for (int x : a) {
    freq[x]++;
}
// freq[v] is how many times v appears
```

Make the array size equal to the largest value plus one.

## Counting characters

```cpp
int cnt[26] = {0};
for (char c : s) cnt[c - 'a']++;
```

This is the same idea applied to letters.

## Counting large or unknown values

When values can be large, use a map:

```cpp
map<long long, int> freq;
for (long long x : a) freq[x]++;
```

For speed, `unordered_map` often works, but it can be attacked with specially crafted inputs in some contests. Prefer `map` or sort-and-count when in doubt.

## Sort and count

Sorting groups equal values together, so you can count runs without any map:

```cpp
sort(a.begin(), a.end());
for (int i = 0; i < n; ) {
    int j = i;
    while (j < n && a[j] == a[i]) j++;
    // value a[i] appears j - i times
    i = j;
}
```

## Using counts to answer questions

Once you have counts, you can answer questions such as "how many values are at least `x`" by summing from the top of the frequency array.

## Try it

Read `n` integers in the range `1` to `10⁶`. Print the value that appears most often, and the smallest such value if there is a tie.
