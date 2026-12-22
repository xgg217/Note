# Set 方法

## 概述

+ 和 List 接口一样，Set 接口也是 Collection 的子接口，因此常用方法和 Collection 接口一样

## 增加

+ add

  ```java
  Set hashSet = new HashSet();
  hashSet.add("xxx");
  hashSet.add("123");
  hashSet.add("xxx");
  hashSet.add(null);
  hashSet.add(null);
  System.out.println(hashSet); // [null, 123, xxx]
  ```
