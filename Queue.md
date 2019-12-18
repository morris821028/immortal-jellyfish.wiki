* `pop()`: O(1)
* `push(value)`: O(1)
* `front()`: O(1)

Implementation option: Realtime or Prev-Evaluation

```java
PQueue<Integer> que = PCollections.emptyQueue(); // []
PQueue<Integer> que1 = que.push(1);              // [1]
PQueue<Integer> que2 = que1.push(2);             // [1, 2]
PQueue<Integer> que3 = que2.pop();               // [2]
PQueue<Integer> que4 = que3.push(3);             // [2, 3]

Assertions.assertNotNull(que1);
Assertions.assertEquals(1, que1.front());
Assertions.assertEquals(1, que2.front());
Assertions.assertEquals(2, que3.front());
Assertions.assertEquals(2, que4.front());
```