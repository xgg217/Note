# 第三代日期类

## LocalDate 日期 年月日

+ 只包含日期，可以获取日期字段

  ```java
  LocalDate ld = LocalDate.now(); 2026-12-09
  ```

## LocalTime 时间 时分秒

+ 只包含时间，可以获取时间字段

  ```java
  LocalTime.now(); // 20:14:04.014723
  ```

## LocalDateTime 日期时间 年月日时分秒

+ 包含日期 + 时间，可以获取日期、时间字段

  ```java
  LocalDateTime now = LocalDateTime.now(); // 获得当前日期时间 的对象

  System.out.println(now); // 2026-12-09T20:10:44.437479700

  // 年
  System.out.println(now.getYear()); // 2026

  // 月
  System.out.println(now.getMonthValue()); // 12
  System.out.println(now.getMonth()); // DECEMBER

  // 日
  System.out.println(now.getDayOfMonth()); // 9

  // 时
  System.out.println(now.getHour()); // 20

  // 分
  System.out.println(now.getMinute()); // 10

  // 秒
  System.out.println(now.getSecond()); // 44
  ```

## DateTimeFormatter 格式日期类

+ 用于格式化（日期时间对象 → 字符串）和解析（字符串 → 日期时间对象）的核心类
+ 它是 SimpleDateFormat 的现代替代品，不可变且线程安全，可以放心地定义为静态常量复用
