# 第一代日期类

## Date

+ 构造器

  ```java
  Date d1 = new Date(); // 获取当前系统时间
  System.out.println(d1); // Wed Dec 09 17:29:11 CST 2026
  ```

  ```java
  Date d2 = new Date(58454546); // 通过指定毫秒数得到时间
  System.out.println(d2); // Fri Jan 02 00:14:14 CST 1970
  ```

## SimpleDateFormat 日期格式化

+ SimpleDateFormat 是 java.text 包中用于格式化（Date → String） 和解析（String → Date） 日期时间的类

+ 注意：SimpleDateFormat 不是线程安全的，多线程环境下需要特别注意（详见下文）
+ Java 8+ 推荐使用 java.time.format.DateTimeFormatter

  ```java
  SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

  // 格式化：Date -> String
  String str = sdf.format(new Date());
  System.out.println(str); // 2025-01-15 14:30:00

  // 解析：String -> Date
  Date date = sdf.parse("2025-01-15 14:30:00");
  System.out.println(date);
  ```

## 常用模式字母

+ 常用模式字母

  ```
  字母     含义          示例
  y         年              yyyy → 2025
  M         月              MM → 01，MMM → Jan
  d         日              dd → 05
  H         小时(0-23)      HH → 14
  h         小时(1-12)      hh → 02
  m         分              mm → 30
  s         秒              ss → 45
  S         毫秒            SSS → 123
  E         星期            EEE → Wed
  a         上午/下午       a → PM
  z         时区            z → CST
  Z         时区            -0800
  X         ISO时区         XXX → +08:00

  w         年中的周数      27
  W         月份中的周数    2
  D         年中的天数      189
  F         月份中的星期    2
  ```

  ```java
  new SimpleDateFormat("yyyy-MM-dd"); // 2025-01-15
  new SimpleDateFormat("yyyy/MM/dd HH:mm:ss"); // 2025/01/15 14:30:00
  new SimpleDateFormat("yyyy年MM月dd日 EEEE"); // 2025年01月15日 星期三
  new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSSXXX"); // ISO 8601
  ```
