# TreeSet

## 概述

+ 当使用无参构造器创建 TreeSet 的时候，仍然是无序的

+ 需要排序时

## 构造器

+ 构造器

  ```java
  构造器                                说明
  TreeSet()                               使用元素自然顺序，元素须实现 Comparable
  TreeSet(Comparator<? super E> c)        使用指定比较器排序
  TreeSet(Collection<? extends E> c)      从集合构造，按自然顺序排序
  TreeSet(SortedSet<E> s)                 从另一个有序集合构造，沿用其比较器
  ```

  ```java
  // 1. 无参：用元素自然顺序（要求元素实现 Comparable）
  TreeSet<Person> s1 = new TreeSet<>();

  // 2. 传入 Comparator：用自定义规则排序
  TreeSet<Person> s2 = new TreeSet<>(Comparator.comparingInt(Person::getAge));

  // 3. 从集合构造（用自然顺序）
  TreeSet<Person> s3 = new TreeSet<>(someCollection);

  // 4. 从 SortedSet 构造（沿用其 Comparator）
  TreeSet<Person> s4 = new TreeSet<>(existingTreeSet);
  ```

  ```java
  // 按年龄升序
  TreeSet<Person> byAge = new TreeSet<>(Comparator.comparingInt(Person::getAge));

  // 按年龄降序
  TreeSet<Person> byAgeDesc = new TreeSet<>(
          Comparator.comparingInt(Person::getAge).reversed());

  // 多字段：年龄升序 → 姓名升序（同时保证唯一性）
  TreeSet<Person> multi = new TreeSet<>(
          Comparator.comparingInt(Person::getAge)
                    .thenComparing(Person::getName));

  // null 安全（TreeSet 本身不允许 null 元素，但 comparator 里 key 可能为 null）
  TreeSet<Person> nullSafe = new TreeSet<>(
          Comparator.comparing(Person::getName,
                              Comparator.nullsLast(Comparator.naturalOrder())));
  ```
