
# Longest Valid Parentheses

A Java program that finds the length of the longest
valid parentheses substring using a stack-based approach.

## Approach

- Initialize a stack with -1 as the base index.
- Push the indices of opening parentheses.
- Pop an index when a closing parenthesis is encountered.
- Calculate and update the maximum valid substring length.

## Complexity

- Time Complexity: O(n)
- Space Complexity: O(n)

## Example

Input: )()())
Output: 4

## How to Run

javac LongestValidParentheses.java
java LongestValidParentheses

## Author

Harshit
