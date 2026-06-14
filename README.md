# 📚 Stack — Complete DSA Guide (Java + Python)

> Full implementation, all methods, properties, classic problems, real-world uses & Monotonic Stack

---

## 📌 What is a Stack?

A **Stack** is a linear data structure that follows **LIFO** — Last In, First Out.

```
Push →  [ 1 | 2 | 3 | 4 ]  ← Top
Pop  ←
```

Think of it like a **stack of plates** — you always add/remove from the top.

---

## ⚙️ Stack in Java — All Methods & Properties

### Using `java.util.Stack`

```java
import java.util.Stack;

Stack<Integer> stack = new Stack<>();

// ✅ Core Methods
stack.push(10);          // Add to top        → [10]
stack.push(20);          // Add to top        → [10, 20]
stack.pop();             // Remove from top   → returns 20, stack = [10]
stack.peek();            // View top          → returns 10 (no removal)
stack.isEmpty();         // Check if empty    → false
stack.size();            // Number of elements → 1
stack.contains(10);      // Search            → true
stack.clear();           // Remove all
stack.search(10);        // 1-based position from top (returns -1 if not found)
```

### Using `java.util.Deque` (Recommended — Faster)

```java
import java.util.ArrayDeque;
import java.util.Deque;

Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);          // push to top
stack.push(20);
stack.pop();             // remove from top → 20
stack.peek();            // view top → 10
stack.isEmpty();         // false
stack.size();            // 1
```

> **Why Deque over Stack?** `Stack` extends `Vector` (thread-safe overhead). `ArrayDeque` is faster for single-threaded use.

### Properties

| Property | Stack (Vector-based) | ArrayDeque |
|----------|---------------------|------------|
| Thread Safe | ✅ Yes (slow) | ❌ No (fast) |
| Null allowed | ✅ Yes | ❌ No |
| Time (push/pop/peek) | O(1) | O(1) |
| Space | O(n) | O(n) |

---

## 🐍 Stack in Python — All Methods

```python
# Python list as Stack
stack = []

stack.append(10)         # push   → [10]
stack.append(20)         # push   → [10, 20]
stack.pop()              # pop    → returns 20, stack = [10]
stack[-1]                # peek   → 10 (no removal)
len(stack) == 0          # isEmpty → False
len(stack)               # size   → 1
10 in stack              # contains → True
stack.clear()            # clear all

# Using collections.deque (thread-safe, faster)
from collections import deque
stack = deque()
stack.append(10)
stack.append(20)
stack.pop()              # → 20
stack[-1]                # peek → 10
```

---

## 🔢 Classic Stack Problems

---

### 🔷 1. Valid Parentheses / Valid Brackets

**Problem:** Check if brackets are balanced: `()[]{}` → valid, `(]` → invalid

```python
def is_valid(s: str) -> bool:
    stack = []
    mapping = {')': '(', ']': '[', '}': '{'}

    for ch in s:
        if ch in mapping:                    # closing bracket
            top = stack.pop() if stack else '#'
            if mapping[ch] != top:
                return False
        else:
            stack.append(ch)                 # opening bracket

    return not stack

# Time: O(n)  Space: O(n)
```

```java
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char ch : s.toCharArray()) {
        if (ch == '(') stack.push(')');
        else if (ch == '[') stack.push(']');
        else if (ch == '{') stack.push('}');
        else if (stack.isEmpty() || stack.pop() != ch) return false;
    }
    return stack.isEmpty();
}
// Time: O(n)  Space: O(n)
```

---

### 🔷 2. Prefix, Infix, Postfix Evaluation

#### What are they?

```
Infix:   (A + B) * C        ← human readable
Prefix:  * + A B C          ← operator before operands
Postfix: A B + C *          ← operator after operands (easiest to evaluate)
```

#### Evaluate Postfix Expression

```python
def eval_postfix(tokens):
    stack = []
    ops = {'+', '-', '*', '/'}

    for token in tokens:
        if token not in ops:
            stack.append(int(token))         # push operand
        else:
            b = stack.pop()                  # right operand
            a = stack.pop()                  # left operand
            if token == '+': stack.append(a + b)
            elif token == '-': stack.append(a - b)
            elif token == '*': stack.append(a * b)
            elif token == '/': stack.append(int(a / b))

    return stack[0]

# ["2","1","+","3","*"] → (2+1)*3 = 9
# Time: O(n)  Space: O(n)
```

#### Infix to Postfix (Shunting Yard)

```python
def infix_to_postfix(expr):
    precedence = {'+': 1, '-': 1, '*': 2, '/': 2, '^': 3}
    stack = []
    output = []

    for ch in expr:
        if ch.isalnum():
            output.append(ch)
        elif ch == '(':
            stack.append(ch)
        elif ch == ')':
            while stack and stack[-1] != '(':
                output.append(stack.pop())
            stack.pop()
        else:
            while stack and stack[-1] != '(' and precedence.get(stack[-1], 0) >= precedence[ch]:
                output.append(stack.pop())
            stack.append(ch)

    while stack:
        output.append(stack.pop())

    return ''.join(output)

# "A+B*C" → "ABC*+"
# Time: O(n)  Space: O(n)
```

---

### 🔷 3. Next Greater Element

**Problem:** For each element, find the next greater element to its right.

```
Input:  [4, 5, 2, 10, 8]
Output: [5, 10, 10, -1, -1]
```

```python
def next_greater(arr):
    n = len(arr)
    result = [-1] * n
    stack = []   # stores indices

    for i in range(n):
        while stack and arr[i] > arr[stack[-1]]:
            idx = stack.pop()
            result[idx] = arr[i]          # found next greater
        stack.append(i)

    return result

# Time: O(n)  Space: O(n)  → MONOTONIC STACK
```

---

### 🔷 4. Largest Rectangle in Histogram

**Problem:** Find largest rectangle area in histogram bars.

```
Input:  heights = [2, 1, 5, 6, 2, 3]
Output: 10
```

```python
def largest_rectangle(heights):
    stack = []   # monotonic increasing stack of indices
    max_area = 0
    heights.append(0)   # sentinel

    for i in range(len(heights)):
        while stack and heights[i] < heights[stack[-1]]:
            h = heights[stack.pop()]
            w = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, h * w)
        stack.append(i)

    return max_area

# Time: O(n)  Space: O(n)
```

---

### 🔷 5. Trapping Rain Water (Stack approach)

```python
def trap(height):
    stack = []
    water = 0

    for i in range(len(height)):
        while stack and height[i] > height[stack[-1]]:
            bottom = stack.pop()
            if not stack:
                break
            h = min(height[stack[-1]], height[i]) - height[bottom]
            w = i - stack[-1] - 1
            water += h * w
        stack.append(i)

    return water

# Time: O(n)  Space: O(n)
```

---

### 🔷 6. Min Stack (Get minimum in O(1))

```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)
        min_val = min(val, self.min_stack[-1] if self.min_stack else val)
        self.min_stack.append(min_val)

    def pop(self):
        self.stack.pop()
        self.min_stack.pop()

    def top(self):
        return self.stack[-1]

    def getMin(self):
        return self.min_stack[-1]

# Time: O(1) all ops  Space: O(n)
```

---

### 🔷 7. Daily Temperatures

**Problem:** For each day, how many days until a warmer temperature?

```
Input:  [73,74,75,71,69,72,76,73]
Output: [1, 1, 4, 2, 1, 1, 0, 0]
```

```python
def daily_temperatures(temps):
    stack = []   # indices
    result = [0] * len(temps)

    for i, t in enumerate(temps):
        while stack and t > temps[stack[-1]]:
            idx = stack.pop()
            result[idx] = i - idx
        stack.append(i)

    return result

# Time: O(n)  Space: O(n)
```

---

## 🏗️ Monotonic Stack — Explained

A **Monotonic Stack** maintains elements in a strictly increasing or decreasing order.

```
Monotonic Increasing Stack:  bottom [1, 3, 5, 8] top  (each > previous)
Monotonic Decreasing Stack:  bottom [8, 5, 3, 1] top  (each < previous)
```

### When to use?
- Next Greater / Smaller Element
- Largest Rectangle
- Rain Water Trapping
- Span of stock prices

### Template

```python
def monotonic_stack(arr):
    stack = []   # monotonic increasing
    result = []

    for i in range(len(arr)):
        # Pop while current breaks the monotonic property
        while stack and arr[i] < stack[-1]:
            result.append(stack.pop())
        stack.append(arr[i])

    return result
```

---

## 🌍 Real-World Uses of Stack

| Use Case | Description |
|----------|-------------|
| Browser Back Button | Pages stored in stack; back = pop |
| Undo / Redo | Text editors push actions to stack |
| Function Call Stack | OS uses stack for function calls |
| Expression Evaluation | Calculators use postfix + stack |
| Syntax Parsing | Compilers validate brackets/braces |
| DFS in Graphs | Depth-First Search uses explicit stack |
| Backtracking | Maze solving, puzzle solving |

---

## ⏱️ Complexity Summary

| Operation | Time | Space |
|-----------|------|-------|
| push | O(1) | O(1) |
| pop | O(1) | O(1) |
| peek | O(1) | O(1) |
| search | O(n) | O(1) |
| Monotonic Stack problems | O(n) | O(n) |
