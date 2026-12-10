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

## 创建

+ 创建

  ```java
  // now()：当前日期时间（系统默认时区）
  LocalDateTime now = LocalDateTime.now();
  // 示例：2026-12-10T14:30:00.123

  // now(ZoneId)：指定时区的当前时间
  LocalDateTime nowInShanghai = LocalDateTime.now(ZoneId.of("Asia/Shanghai"));

  // of(...)：构造指定值
  LocalDateTime dt = LocalDateTime.of(2026, 12, 10, 14, 30, 0);
  // 2026-12-10T14:30

  LocalDateTime dt2 = LocalDateTime.of(2026, Month.DECEMBER, 10, 14, 30, 45, 500_000_000);
  // 2026-12-10T14:30:45.500

  // ofInstant：从 Instant + 时区构造
  LocalDateTime fromInstant = LocalDateTime.ofInstant(Instant.now(), ZoneId.systemDefault());
  ```

## 解析

+ 解析

  ```java
  // parse：解析 ISO 字符串
  LocalDateTime parsed = LocalDateTime.parse("2026-12-10T14:30:00");
  // 2026-12-10T14:30

  // parse + 自定义格式器
  DateTimeFormatter fmt = DateTimeFormatter.ofPattern("uuuu-MM-dd HH:mm:ss");
  LocalDateTime parsed2 = LocalDateTime.parse("2026-12-10 14:30:00", fmt);
  ```

## 获取字段

+ 获取字段

  ```java
  LocalDateTime dt = LocalDateTime.of(2026, 12, 10, 14, 30, 45, 123_000_000);

  dt.getYear();          // 2026
  dt.getMonthValue();    // 12（1-12）
  dt.getMonth();         // Month.DECEMBER
  dt.getDayOfMonth();    // 10
  dt.getDayOfWeek();     // DayOfWeek.THURSDAY
  dt.getDayOfYear();     // 344
  dt.getHour();          // 14
  dt.getMinute();        // 30
  dt.getSecond();        // 45
  dt.getNano();          // 123000000
  ```

## 比较

+ 比较

  ````java
  LocalDateTime a = LocalDateTime.of(2026, 12, 10, 14, 30);
  LocalDateTime b = LocalDateTime.of(2026, 12, 11, 9, 0);

  a.isBefore(b);   // true
  a.isAfter(b);    // false
  a.isEqual(b);    // false
  a.equals(b);     // false（字段完全一致才为 true）
  a.compareTo(b);  // 负数（a 早于 b）
  ```

## 加减运算

+ 加减运算 均返回新实例

+ 通用形式：`plus(long, TemporalUnit)` / `minus(long, TemporalUnit)` ，例如 `dt.plus(2, ChronoUnit.WEEKS)`

  ```java
  LocalDateTime dt = LocalDateTime.of(2026, 12, 10, 14, 30);

  dt.plusYears(1);     // 2027-12-10T14:30
  dt.plusMonths(2);    // 2027-02-10T14:30
  dt.plusDays(5);      // 2026-12-15T14:30
  dt.plusHours(3);     // 2026-12-10T17:30
  dt.plusMinutes(30);  // 2026-12-10T15:00
  dt.plusSeconds(15);  // 2026-12-10T14:30:15
  dt.plusNanos(1_000); // 2026-12-10T14:30:00.000001

  dt.minusDays(10);    // 2026-11-30T14:30
  dt.minusHours(14);   // 2026-12-10T00:30
  ```

## 设置字段

+ 设置字段（返回新实例）

  ```java
  LocalDateTime dt = LocalDateTime.of(2026, 12, 10, 14, 30);

  dt.withYear(2030);        // 2030-12-10T14:30
  dt.withMonth(1);          // 2026-01-10T14:30
  dt.withDayOfMonth(1);     // 2026-12-01T14:30
  dt.withHour(0);           // 2026-12-10T00:30
  dt.withMinute(0);         // 2026-12-10T14:00
  dt.withSecond(0);         // 2026-12-10T14:30:00
  dt.withNano(0);           // 2026-12-10T14:30

  // truncatedTo：截断到指定精度
  dt.truncatedTo(ChronoUnit.DAYS);    // 2026-12-10T00:00
  dt.truncatedTo(ChronoUnit.HOURS);   // 2026-12-10T14:00
  ```

## 计算时间差

+ 计算时间差

+ 注意： `until` / `between` 以单个单位返回时会截断小数部分，比如 54 小时 30 分返回小时数是 54 而非 54.5
+ 需要更细粒度差异时，分别用不同单位计算

  ```java
  LocalDateTime start = LocalDateTime.of(2026, 12, 10, 9, 0);
  LocalDateTime end   = LocalDateTime.of(2026, 12, 12, 15, 30);

  // until：计算到目标的时间量，以指定单位返回
  start.until(end, ChronoUnit.DAYS);    // 2
  start.until(end, ChronoUnit.HOURS);   // 54
  start.until(end, ChronoUnit.MINUTES); // 3270

  // 也可以直接调用对应单位的方法
  ChronoUnit.DAYS.between(start, end);  // 2
  ChronoUnit.HOURS.between(start, end); // 54

  // 精确的“几年几个月几天”用 Period
  Period p = Period.between(start.toLocalDate(), end.toLocalDate());
  // P2D（这里日期部分差 2 天）
  ```

