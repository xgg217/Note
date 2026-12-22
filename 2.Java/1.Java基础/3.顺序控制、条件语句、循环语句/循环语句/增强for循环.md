# 增强 for 循环

## 概述

+ 增强 for 循环可以代替 Iterator 迭代器

+ 特点：增强for就是简化版的 Iterator 迭代器，本质一样

+ 只能用于遍历集合 或者 数组

## 语法

+ 基本语法

  ```java
  for (元素类型 元素名: 集合名或数组名) {
    // 访问元素
    元素名
  }
  ```

## 底层原理

+ 增强 for 是编译期语法糖，编译器会展开成等价代码：

+ 集合 → 展开为 Iterator 遍历：

  ```java
  // 源码
  for (String s : list) { ... }

  // 编译后等价
  for (Iterator<String> it = list.iterator(); it.hasNext(); ) {
      String s = it.next();
      ...
  }
  ```

+ 数组 → 展开为索引遍历：

  ```java
  // 源码
  for (int n : nums) { ... }

  // 编译后等价
  for (int i = 0; i < nums.length; i++) {
      int n = nums[i];
      ...
  }
  ```

## 核心限制：不能修改集合结构

+ 增强 for 遍历中不能增删集合元素（结构性修改），否则：

  + 集合：下一次迭代抛 ConcurrentModificationException

  + 数组：长度固定，本就不能增删

  ```java
  List<String> list = new ArrayList<>(List.of("a", "b", "c"));
  for (String s : list) {
      if (s.equals("b")) {
          list.remove(s);   // 抛 ConcurrentModificationException
      }
  }
  ```

+ 正确做法：用 Iterator.remove() 或 removeIf：

  ```java
  list.removeIf(s -> s.equals("b"));
  ```

+ 注意：修改元素内容（调用元素自身方法、修改对象字段）是允许的，因为不改变集合结构：

  ```java
  List<StringBuilder> list = new ArrayList<>(List.of(new StringBuilder("a")));
  for (StringBuilder sb : list) {
      sb.append("!");   // 允许，修改的是元素对象，不是集合结构
  }
  ```

+ 但若是 List<String> 想替换元素，增强 for 的循环变量是副本，赋值无效：

  ```java
  for (String s : list) {
      s = "x";   // 无效，只改了局部变量
  }
  // 需用 ListIterator.set() 或索引 for
  ```

## 示例

+ 数组

  ```java
  int[] nums = {1, 2, 3};
  for (int n : nums) {
      System.out.println(n);
  }
  ```

  ```java`
  String[] strs = {"a", "b"};
  for (String s : strs) {
      System.out.println(s);
  }
  ```

+ 集合

  ```java
  List<String> list = List.of("a", "b", "c");
  for (String s : list) {
      System.out.println(s);
  }
  ```

  ```
  Set<Integer> set = Set.of(1, 2, 3);
  for (int n : set) {          // 自动拆箱
      System.out.println(n);
  }
  ```

+ Map 的遍历

  ```java
  Map<String, Integer> map = Map.of("a", 1, "b", 2);

  // 遍历键值对（最常用）
  for (Map.Entry<String, Integer> e : map.entrySet()) {
      System.out.println(e.getKey() + "=" + e.getValue());
  }

  // 只遍历键
  for (String k : map.keySet()) { ... }

  // 只遍历值
  for (Integer v : map.values()) { ... }
  ```

