# Longest Valid Parentheses - Java

## Problem Statement
Given a string containing only '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

## Examples
Input     Output 
"(()"       2 
")()())"    4 
""          0 
"()(())"    6 

## Approach: Stack
We use the Stack data structure to store indexes.

### Algorithm
1. Create a stack and initially push -1.
2. Traverse the string character by character.
3. If the character is '(', push its index.
4. If the character is ')', pop the stack.
5. If the stack becomes empty, push the current index.
6. Otherwise, calculate the valid substring length.
7. Update the maximum length.

## Complexity Analysis
- Time Complexity: O(n)
- Space Complexity: O(n)

## Programming Language
Java

## How to Run
1. Clone this repository.
2. Compile the Java file:
   javac LongestValidParentheses.java

3. Run the program:
   java LongestValidParentheses
