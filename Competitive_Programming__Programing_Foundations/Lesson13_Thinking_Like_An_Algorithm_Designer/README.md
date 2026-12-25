# Thinking Like an Algorithm Designer

## Why it matters

Good contest programmers spend more time thinking than typing. They find a method first, check it, and only then write code. This habit avoids writing a fast-looking solution to the wrong problem.

## A four-step routine

1. **Restate the problem** in your own words, with a small example.
2. **Find a simple method**, even a slow one. A brute-force idea is a valid starting point.
3. **Ask how to speed it up.** What work is repeated? Can you remember results, sort the data, or count instead of checking each item?
4. **Check on the samples and on your own small tests** before coding the final version.

## Example

Problem: given an array, find the largest sum of any contiguous part.

- Simple method: try every start and end, and add the numbers in between. Correct, but it may be too slow for large arrays.
- Better idea: as you move through the array, keep the best sum ending at the current position. If that sum drops below zero, start over. This is linear time.

You reached the fast method by starting from a correct slow one.

## Write the idea down

Before coding, write three lines: the method, why it's correct, and how long it takes. If you can't explain why it's correct, you don't have a solution yet.

## Try it

Pick one problem you've already solved. Write down the simple method you would have tried first, and then describe how to improve it, without looking at your code.
