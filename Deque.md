* `popFront()`: O(1)
* `popBack()`: O(1)
* `pushFront(value)`: O(1)
* `pushBack(value)`: O(1)
* `front()`: O(1)
* `back()`: O(1)

Implementation option: Prev-Evaluation, ...(To be implemented)

```java
PDeque<Integer> que = PCollections.emptyDeque(); // []
PDeque<Integer> que1 = que.pushFront(1);         // [1]
PDeque<Integer> que2 = que1.pushBack(2);         // [1, 2]
PDeque<Integer> que3 = que2.popFront();          // [2]
PDeque<Integer> que4 = que3.pushFront(3);        // [3, 2]

Assertions.assertEquals(1, que1.back());
Assertions.assertEquals(2, que2.back());
Assertions.assertEquals(2, que3.front());
Assertions.assertEquals(2, que4.back());
```