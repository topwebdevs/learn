# Stacks and Their Applications

## Why it matters

A stack returns the most recently added item first. This last-in, first-out behavior matches problems about nesting, matching pairs, and undoing the latest change.

## Basic operations

```cpp
stack<int> st;
st.push(3);
st.push(7);
cout << st.top() << "\n";  // 7
st.pop();                  // removes 7
cout << st.empty() << "\n"; // 0 (false)
```

`top()` and `pop()` on an empty stack are undefined behavior. Check `empty()` first.

## Matching brackets

```cpp
stack<char> st;
bool ok = true;
for (char c : s) {
    if (c == '(' || c == '[') st.push(c);
    else {
        if (st.empty()) { ok = false; break; }
        char open = st.top(); st.pop();
        if ((c == ')' && open != '(') || (c == ']' && open != '[')) {
            ok = false;
            break;
        }
    }
}
ok = ok && st.empty();
```

The string is balanced only if every closing bracket matches the most recent open one, and nothing is left open at the end.

## Other uses

- Evaluate expressions, such as Reverse Polish notation.
- Undo and redo operations.
- Track nested structure, such as depth in a tree or a path.
- Keep a list of unresolved items to match with later ones.

The monotonic stack in lesson 33 is a stack used with an ordering rule.

## Try it

Read a string of brackets `()[]` and print `YES` if it's balanced and `NO` otherwise. Test with `([)]` and `(()[])`.
