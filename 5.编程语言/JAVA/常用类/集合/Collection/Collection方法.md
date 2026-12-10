# Collection方法

## 添加

+ boolean add(E e)

  + 向集合中添加一个元素。如果集合因调用而改变，则返回 true

  + 注意：某些集合（如 Set）如果元素已存在，可能会返回 false

  ```java
  Collection<String> coll = new ArrayList<>();
  coll.add("Apple");
  coll.add("Banana");
  coll.add("Orange");
  System.out.println("集合内容: " + coll); // [Apple, Banana, Orange]
  ```

+ boolean addAll(Collection<? extends E> c)

  + 将指定集合中的所有元素添加到当前集合中。如果当前集合因调用而改变，则返回 true

  ```java
  Collection<String> coll = new ArrayList<>();
  coll.add("Apple");
  coll.add("Orange");

  Collection<String> other = new ArrayList<>();
  other.add("Orange");
  other.add("Grape");
  coll.addAll(other);

  System.out.println("addAll 后: " + coll); // [Apple, Orange, Orange, Grape]
  ```

## 删除

+ boolean remove(Object o)

  + 从集合中移除指定元素的单个实例（如果存在）。如果集合发生改变，则返回 true。

  ```java
  Collection<String> coll = new ArrayList<>();
  coll.add("Apple");
  coll.add("Banana");
  coll.add("Orange");

  coll.remove("Banana");

  System.out.println("移除 Banana 后: " + coll); // [Apple, Orange]
  ```

+ boolean removeAll(Collection<?> c)

  + 移除当前集合中那些也包含在指定集合中的所有元素（求差集）。如果当前集合发生改变，则返回 true

+ `default boolean removeIf(Predicate<? super E> filter)` 删除满足给定谓词的所有元素

+ void clear()

  + 移除集合中的所有元素

## 查询

+ boolean contains(Object o)

  + 如果集合包含指定的元素，则返回 true

  ```java
  Collection<String> coll = new ArrayList<>();
  coll.add("Banana");

  System.out.println("包含 Banana? " + coll.contains("Banana")); // true
  ```

+ boolean containsAll(Collection<?> c)

  + 如果当前集合包含指定集合中的所有元素，则返回 true

+ boolean isEmpty()

  + 如果集合不包含任何元素，则返回 true

## 长度

+ int size()

  + 返回集合中的元素数量

  ```java
  Collection<String> coll = new ArrayList<>();
  coll.add("Apple");
  coll.add("Banana");
  coll.add("Orange");

  System.out.println("大小: " + coll.size()); // 3
  ```

## 交集

+ boolean retainAll(Collection<?> c)

  + 仅保留当前集合中那些也包含在指定集合中的元素（求交集）。如果当前集合发生改变，则返回 true

  ```java
  Collection<String> coll = new ArrayList<>();
  coll.add("Apple");
  coll.add("Banana");
  coll.add("Orange");

  Collection<String> other = new ArrayList<>();
  other.add("Orange");
  other.add("Grape");
  coll.addAll(other);

  coll.retainAll(other); // 仅保留 other 中也有的元素
  System.out.println("retainAll 后: " + coll); // [Orange, Orange, Grape]
  ```
