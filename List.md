## Array (Vector, List) ##

* `pushBack(value)`: O(log n)
* `popBack()`: O(log n)
* `set(index, value)`: O(log n)
* `get(index)`: O(log n)

Implementation option: Balanced Tree(Default), Braun Tree

```java
PList<Integer> a = PCollections.emptyList();
for (int i = 0; i < 10; i++)
    a = a.pushBack(null);
a = a.set(0, 1);
a = a.set(1, 1);
for (int i = 2; i < 10; i++)
    a = a.set(i, a.get(i - 1) + a.get(i - 2));
Assertions.assertEquals("{size=10, [1, 1, 2, 3, 5, 8, 13, 21, 34, 55]}", a.toString());
a = a.popBack();
Assertions.assertEquals("{size=9, [1, 1, 2, 3, 5, 8, 13, 21, 34]}", a.toString());
```

### Balanced Tree ###

* `pushBack(value)`: O(log n) - amortized O(1)  
  The worst case is O(log n), but push n elements is O(n)
* `popBack()`: O(log n) - amortized O(1)  
  The worst case is O(log n), but pop n elements is O(n)
* `set(index, value)`: strict O(log n)
* `get(index)`: strict O(log n)

### Braun Tree ###

* `pushBack(value)`: strict O(log n)
* `popBack()`: strict O(log n)
* `set(index, value)`: strict O(log n)
* `get(index)`: strict O(log n)