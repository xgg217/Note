# Set 遍历

## 概述

+ 同 Collection 的遍历方式一样
+ 因为 Set 接口是 Collection 接口的子接口

## 不能使用索引的方式遍历

## 方式1 迭代器

+ code

  ```java
  Set hashSet = new HashSet();
  hashSet.add("xxx");
  hashSet.add("123");
  hashSet.add("xxx");
  hashSet.add(null);
  hashSet.add(null);

  Iterator iterator = hashSet.iterator();
  while (iterator.hasNext()) {
      Object next =  iterator.next();

  }
  ```

## 方式2 增强for

+ code

  ```java
  Set hashSet = new HashSet(Set.of("1", "2"));

  for (Object o :hashSet) {
      System.out.println(o);
  }
  ```

