# Understanding Problem Constraints

## Why it matters

The constraints section of a problem is a hint about the intended solution. Before you write any code, read the limits and ask which complexity they allow. This often tells you the method.

## Read the limits as a guide

| Largest n | Likely intended complexity |
|---|---|
| n ≤ 10 | Exponential or factorial, such as trying all permutations |
| n ≤ 20 | Bitmask over subsets, O(2ⁿ) |
| n ≤ 500 | O(n³) |
| n ≤ 5000 | O(n²) |
| n ≤ 2 × 10⁵ | O(n log n) |
| n ≤ 10⁹ | O(log n) or O(1), or a formula |

These are the typical matches. The exact limit still depends on the operations per step, so confirm with an estimate.

## Check values, not just sizes

Constraints also limit values. If a number can be up to `10⁹` and you add up `2 × 10⁵` of them, the sum can reach `2 × 10¹⁴`, which needs `long long`. Read both the sizes and the values.

## Multiple test cases

Some problems give a number `t` of test cases, with a total limit on `n` across all tests. Your per-test work must respect the total, not `t` times the maximum.

## Hidden constraints

Problems often say "the answer fits in a 64-bit integer" or "the array is not empty". Treat these as guarantees you can rely on, and check the statement for them.

## Try it

Take a problem statement and list every constraint. For each, write the largest possible value and decide which data type it needs. Then state the complexity the limits suggest.
