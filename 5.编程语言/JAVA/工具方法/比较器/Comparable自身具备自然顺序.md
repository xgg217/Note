# Comparable 内部自然顺序

## 概述

+ 元素类实现 Comparable，表示“我这类对象天生就能比大小”。排序时无需额外传规则

  ```java
  public class Person implements Comparable<Person> {
      private String name;
      private int age;

      @Override
      public int compareTo(Person other) {
          return Integer.compare(this.age, other.age); // 按年龄自然排序
      }
  }

  List<Person> list = new ArrayList<>();
  Collections.sort(list);          // 直接用自然顺序
  TreeSet<Person> set = new TreeSet<>(); // 也依赖 compareTo 去重排序
  ```

+ 特点：一旦实现，所有默认排序都走这套规则；想换规则就得改类，灵活性差
