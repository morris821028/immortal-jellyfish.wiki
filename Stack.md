* `pop()`: O(1)
* `push(value)`: O(1)
* `top()`: O(1)

```java
PStack<Integer> stk = PCollections.emptyStack(); // []
PStack<Integer> stk1 = stk.push(1);              // [1]
PStack<Integer> stk2 = stk1.push(2);             // [1, 2]
PStack<Integer> stk3 = stk2.pop();               // [1]
PStack<Integer> stk4 = stk3.push(3);             // [1, 3]

Assertions.assertEquals(1, stk1.top());
Assertions.assertEquals(2, stk2.top());
Assertions.assertEquals(1, stk3.top());
Assertions.assertEquals(3, stk4.top());
```