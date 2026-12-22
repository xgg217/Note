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

## 静态方法

+ 注意：`nullsFirst(null)` / `nullsLast(null)` 等价于 `nullsFirst(naturalOrder())` / `nullsLast(naturalOrder())`

  ```
  方法                 作用                           要求
  naturalOrder()        自然顺序（升序）                元素实现 Comparable
  reverseOrder()        自然顺序的逆序                  元素实现 Comparable
  nullsFirst(cmp)       null 排最前，其余用 cmp         cmp 可为 null（表示自然顺序）
  nullsLast(cmp)        null 排最后，其余用 cmp         同上
  ```

## 多字段级联排序

+ `thenComparing(keyExtractor)` 默认用 key 的自然顺序

+ 某个字段要降序，用 `thenComparing(keyExtractor, Comparator.reverseOrder())` ，不要在中间随意插 `.reversed()`，因为 `reversed()` 作用于它前面整条链，容易把前面的规则也反转

+ 原始类型字段用 `thenComparingInt`/Long/Double 避免装箱

  ```java
  // 年龄升序 → 姓名升序 → 薪资降序
  Comparator<Person> cmp = Comparator
          .comparingInt(Person::getAge)
          .thenComparing(Person::getName)
          .thenComparing(Person::getSalary, Comparator.reverseOrder());

  list.sort(cmp);
  ```

+ `thenComparing` 与 `thenComparingInt`

  + 排序键是 int / Integer → 优先 `thenComparingInt`（省装箱、语义清晰）
  + 排序键是 long / double → 用 `thenComparingLong` / `thenComparingDouble`
  + 排序键是 String 或其他对象 → 用 `thenComparing`
  + 需要对 int 键自定义比较器（如降序）→ 用 `thenComparing(e -> e.getAge(), 自定义Comparator)` 更灵活

## null 值处理

+ comparing 提取的 key 为 null 会直接 NPE

+ 注意 nullsFirst/nullsLast 包的是key 的比较器，不是外层比较器，位置别放错

  ```java
  Comparator<Person> byName = Comparator.comparing(
          Person::getName,
          Comparator.nullsLast(Comparator.naturalOrder())
  );
  // 或 nullsFirst
  ```

## 示例

+ 典型场景 1：多字段排序中某字段用自然顺序

  ```java
  // 按年龄升序，年龄相同按姓名字典序
  Comparator<Person> cmp = Comparator
          .comparingInt(Person::getAge)
          .thenComparing(Person::getName, Comparator.naturalOrder());
  thenComparing(keyExtractor, comparator) 的第二参数需要 Comparator，naturalOrder() 正好补位。其实 thenComparing(keyExtractor) 单参数版默认就是自然顺序，但显式写出更清晰，也便于后续替换。
  ```

+ 典型场景 2：需要逆序的自然顺序

  ```java
  Comparator<String> desc = Comparator.naturalOrder().reversed();
  // 等价于 Comparator.reverseOrder()
  ```

+ 典型场景 3：null 安全的自然顺序

  ```java
  Comparator<String> nullSafe = Comparator.nullsLast(Comparator.naturalOrder());
  // null 排最后，其余按字典序
  ```

+ 典型场景 4：作为默认值/参数传递

  ```java
  public <T extends Comparable<? super T>> void sort(List<T> list, Comparator<T> cmp) { ... }
  sort(list, Comparator.naturalOrder()); // 不传自定义规则时用自然顺序
  ```

+ 最大值

  ```java
  List list = new ArrayList();
  list.add("tom");
  list.add("smith");
  list.add("king235");
  list.add("milan");

  Object max = Collections.max(list, new Comparator() {
      @Override
      public int compare(Object o1, Object o2) {
          return ((String)o1).length() - ((String)o2).length();
      }
  });
  System.out.println(max); // king235
  ```

+ 在类内部实现比较方法 请使用 Comparable
