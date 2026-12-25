# Strings and Characters

## Why it matters

Many problems give input as words, lines, or grids of characters. Handling them correctly means knowing how strings store characters and how to read them.

## Reading a string

```cpp
string word;
cin >> word;        // reads one word, stops at whitespace

string line;
getline(cin, line); // reads an entire line
```

## Characters

A `char` is a small integer under the hood. Each letter has a number:

```cpp
char c = 'a';
cout << (int)c << "\n";        // 97
cout << (char)('a' + 2) << "\n"; // 'c'
```

Useful checks and conversions:

```cpp
isdigit(c);     // '0' to '9'
isalpha(c);     // a letter
isupper(c);     // 'A' to 'Z'
tolower(c);     // lowercase version
int idx = c - 'a';  // 0 for 'a', 25 for 'z'
```

Include `<cctype>` when you use these functions. They take an `int`-compatible value; use them on values that are ordinary characters.

## Common string operations

```cpp
string s = "hello";
cout << s.size() << "\n";   // 5
cout << s[0] << "\n";       // 'h'
s += " world";              // append
cout << s.substr(0, 5) << "\n"; // "hello"
reverse(s.begin(), s.end());    // needs <algorithm>
```

`size()` is the length. Indices run from `0` to `size() - 1`.

## Counting characters

```cpp
int counts[26] = {0};
for (char c : s) {
    if (c >= 'a' && c <= 'z') counts[c - 'a']++;
}
```

This pattern shows up in many problems, and you'll use it again in the frequency lessons.

## Try it

Read one line and print how many vowels it contains, counting `a`, `e`, `i`, `o`, `u` in either case.
