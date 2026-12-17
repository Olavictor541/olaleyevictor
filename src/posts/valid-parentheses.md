---
title: 20. Valid Parentheses
subtitle: Several attempts, and the moment I realised I needed a stack
date: 2026-11-07
kind: leetcode
difficulty: Easy
problem: https://leetcode.com/problems/valid-parentheses/
tags: [stack, strings]
---

## The problem

You're given a string made only of brackets: `( ) [ ] { }`. Decide whether every bracket is closed by the same type, in the right order. `"([])"` is valid. `"(]"` and `"([)]"` are not.

It's marked Easy, and it took me aaaahh lot of tries. I'm keeping all recent three here, because the wrong ones taught me more than the right one.

## Attempt 1: checking positions

My first idea was to look at specific spots in the string: the first character, the second, the last, the second-to-last. Then I wrote rules for whatever patterns showed up in the examples.

```cpp
class Solution {
public:
    bool isValid(string s) {
        // get the size of s
        int length = s.size() - 1;

        if ( s.size() == 1)
            return false;
        // compare the first character with the next one to see if it's the right closing paranthesis
        if(s[0] == '{' && s[length] == '}')
            return true;

        if((s[length] == '{') || s[0] == ']')
            return false;

        if(s[length - 1] == ')' && s[1] != '(')
            return false;

        if((s[0] == '(' || s[0] != '(') && s[1] != ')'){
            if((s[1] == '{' && s[length -1] != '}') || s[1] == '}')
                return false;

            if(s[length] != ')')
                return false ;

            if((s[1] == '[') && s[length - 1] != ']')
                return false;

            if((s[1] == ']'))
                return false;
        }

        else if(s[0] == '{' && s[1] != '}'){
            if(s[3] != '}')
                return false;
        }

        return true;
    }
};
```

It passed the examples, which made me think I was close. I wasn't. I was matching the *examples*, not the *rule*. Two inputs show it:

- `"{(})"` returns **true**, but the `(` is never closed.
- `"[]{}"` returns **false**, even though it's perfectly valid.

Every new case needed another `if`, and there will always be another case: brackets can nest as deep as they like, so no fixed set of positions can ever be enough.

## Attempt 2: a stack (almost)

My key observation was that a closing bracket always has to match the **most recently opened** bracket that's still open. Last opened, first closed. That's exactly how a **stack** works.

So I kept an array of open brackets, with `count` marking the top:

- see an opening bracket → push it (`arr[count]`, then `count + 1`)
- see a closing bracket → it must match the top (`arr[count - 1]`), then pop (`count - 1`)
- at the end, the string is valid only if nothing is left open (`count == 0`)

```cpp
class Solution {
public:
    bool isValid(string s) {
        // get the size of s
        int size = s.length();

        if ( size == 0)
            return false;

        // create an array to store my open elements
        char arr[size];

        int count = 0;
        for(int i = 0; i < size; i++){
            if(s[i] == '(' || s[i] == '[' || s[i] == '{'){
                arr[count] = s[i];
                count = count + 1;
                continue;
            }

            else if(s[i] == ')' && arr[count - 1] != '('){
                return false;
            }
            else if(s[i] == '}' && arr[count - 1] != '{'){
                return false;
            }
            else if(s[i] == ']' && arr[count - 1] != '['){
                return false;
            }

            count = count - 1;
        }

        if(count == 0)
            return true;
        else
            return false;
    }
};
```

The idea was right, but there's a bug. What if a closing bracket shows up when **nothing is open**, like `"]"`? Then `count` is `0`, and the code reads `arr[count - 1]`, which is `arr[-1]`: memory outside the array. In C++ that's undefined behaviour, so the result can't be trusted.

## Attempt 3: accepted

If a closing bracket arrives and the stack is empty, there's nothing for it to close, so the string can't be valid.

```cpp
class Solution {
public:
    bool isValid(string s) {
        // get the size of s
        int size = s.length();

        if ( size == 0)
            return false;

        // create an array to store my open elements
        char arr[size];

        int count = 0;
        for(int i = 0; i < size; i++){
            if(s[i] == '(' || s[i] == '[' || s[i] == '{'){
                arr[count] = s[i];
                count = count + 1;
                continue;
            }

            if(count == 0){
                return false;
            }
            else if(s[i] == ')' && arr[count - 1] != '('){
                return false;
            }
            else if(s[i] == '}' && arr[count - 1] != '{'){
                return false;
            }
            else if(s[i] == ']' && arr[count - 1] != '['){
                return false;
            }

            count = count - 1;
        }

        if(count == 0)
            return true;
        else
            return false;
    }
};
```
Accepted. 😮‍💨

## Complexity

- Time: O(n)
- Space: O(n)


## What I learned

- Passing the examples isn't the same as solving the problem.
  
