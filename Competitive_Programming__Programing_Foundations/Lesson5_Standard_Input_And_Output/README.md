# Standard Input and Output

## Why it matters

Every submission reads from standard input and writes to standard output. Reading and writing correctly, and fast enough for large inputs, is the first thing a solution must do.

## Reading input

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<long long> values(n);
    for (int i = 0; i < n; i++) {
        cin >> values[i];
    }
    return 0;
}
```

`cin >> x` skips whitespace, including spaces, tabs, and newlines, so one command reads numbers that are spread across lines.

The two lines `ios::sync_with_stdio(false)` and `cin.tie(nullptr)` speed up I/O on large inputs. Use them in every solution.

## Reading whole lines

```cpp
string line;
getline(cin, line);
```

Mixing `cin >>` and `getline` is a common trap. After `cin >> n`, a newline remains in the buffer, so `getline` returns an empty string. Call `cin.ignore()` once to skip it, or read everything with `getline`.

## Writing output

```cpp
cout << answer << "\n";   // fast
cout << endl;             // also flushes, which is slow when repeated
```

Use `"\n"` instead of `endl` inside loops. For many values, build the output in a `string` or write them with spaces and one newline at the end, exactly as the problem asks.

## Try it

Write a program that reads `n`, then `n` integers, and prints their sum on one line. Test it with input split across several lines, such as `3\n1 2\n3`.
