# Comparable 内部自然顺序

## compareTo 方法

+ 负数 (< 0)：当前对象 小于 参数对象
+ 0：当前对象 等于 参数对象
+ 正数 (> 0)：当前对象 大于 参数对象

## 注意点

+ 不要用减法 整数溢出时会出错，使用 `Integer.compare(a, b)`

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

## 示例

+ 示例

  ```java
  class Employee {
      private String name = "";
      private double sal = 0;
      private MyDate birthday;

      public Employee(String name, Double sal, MyDate birthday) {
          this.name = name;
          this.sal = sal;
          this.birthday = birthday;
      }

      public String getName() {
          return name;
      }

  }

  class MyDate implements Comparable<MyDate> {
      private int year;
      private int month;
      private int day;

      public MyDate(int year, int month, int day) {
          this.year = year;
          this.month = month;
          this.day = day;
      }

      // 重写比较方法
      @Override
      public int compareTo(MyDate other) {
          // 比较年
          int y = Integer.compare(this.year, other.year);
          if (y != 0) {
              return y;
          }

          // 比较月
          int m = Integer.compare(this.month, other.month);
          if (m != 0) {
              return m;
          }

          // 比较日
          int d = Integer.compare(this.day, other.day);
          if (d != 0) {
              return d;
          }
          return 0;
      }

  }

   ArrayList<Employee> arrayList = new ArrayList<>();
  Employee e1 = new Employee("小刚刚", 100.0, new MyDate(1993, 8, 18));
  Employee e2 = new Employee("小蜜糖", 100.0, new MyDate(1992, 3, 21));
  Employee e3 = new Employee("小刚刚", 100.0, new MyDate(2021, 8, 26));
  arrayList.add(e1);
  arrayList.add(e2);
  arrayList.add(e3);

  Collections.sort(arrayList,
        Comparator.comparing(Employee::getName)
                // 比较年份
                .thenComparing(e -> e.getMyDate()));
  ```
