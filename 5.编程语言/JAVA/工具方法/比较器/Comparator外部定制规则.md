# Comparator 外部定制规则

## 概述

+ 比较逻辑独立于元素类，可随时传入不同规则，同一类型可有任意多套排序

  ```java
  // 按年龄
  Comparator<Person> byAge = Comparator.comparingInt(Person::getAge);
  // 按姓名
  Comparator<Person> byName = Comparator.comparing(Person::getName);
  // 级联：年龄相同按姓名
  Comparator<Person> byAgeThenName = byAge.thenComparing(byName);

  list.sort(byName);
  list.sort(byAgeThenName);
  ```

+ 特点：不改元素类，规则可组合、可复用、可逆序，是 Java 8 之后更推荐的排序方

## 方法

+ key 是原始类型时优先用 comparingInt/Long/Double，避免装箱开销，也避免 comparing 对 Integer 比较时的额外开销

  ```java
  方法                                  适用 key 类型             是否装箱
  comparing(Function)                     任意 Comparable 类型        会装箱
  comparingInt(ToIntFunction)             int                         不装箱
  comparingLong(ToLongFunction)           long                        不装箱
  comparingDouble(ToDoubleFunction)       double                      不装箱
  ```
