## Priority Queue ##

* `push(value)`: O(log n)
* `pop()`: O(log n)
* `top()`: O(1)

Implementation option: Braun Tree

```java
PPriorityQueue<Integer> p = PCollections.emptyPriorityQueue(Integer::compare);
p = p.push(30);
Assertions.assertEquals(30, p.top());
Assertions.assertEquals(1, p.size());
p = p.push(100);
Assertions.assertEquals(30, p.top());
Assertions.assertEquals(2, p.size());
p = p.push(25);
Assertions.assertEquals(25, p.top());
Assertions.assertEquals(3, p.size());
p = p.push(40);
Assertions.assertEquals(25, p.top());
Assertions.assertEquals(4, p.size());
```