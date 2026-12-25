# Setting Up Your C++ Environment

## Why it matters

Contests use C++ compilers with specific settings. Practicing with the same compiler and flags prevents "it works on my machine" surprises during a contest.

## Install a compiler

- **Linux**: install `g++` from your package manager, for example `sudo apt install g++`.
- **macOS**: install the Xcode command-line tools with `xcode-select --install`, or use Homebrew's `gcc`.
- **Windows**: use WSL and install `g++` inside it, or install MinGW.

Check that it works:

```bash
g++ --version
```

## Your first program

Save this as `hello.cpp`:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    cout << "Hello, contest!" << "\n";
    return 0;
}
```

Compile and run it:

```bash
g++ -std=c++17 -O2 -Wall -o hello hello.cpp
./hello
```

`-std=c++17` selects the language version, `-O2` turns on optimization, and `-Wall` shows common warnings. Treat every warning as a possible bug.

## A simple workflow

Keep one folder per problem. Store the sample input in `input.txt` and expected output in `expected.txt`. Then run:

```bash
./solution < input.txt > output.txt
diff output.txt expected.txt
```

No output from `diff` means the output matches.

## Try it

Compile and run `hello.cpp`. Then change the message, recompile, and run again.
