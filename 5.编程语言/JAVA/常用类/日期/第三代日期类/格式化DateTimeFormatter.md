# DateTimeFormatter

## DateTimeFormatter 格式日期类

+ 用于格式化（日期时间对象 → 字符串）和解析（字符串 → 日期时间对象）的核心类
+ 它是 SimpleDateFormat 的现代替代品，不可变且线程安全，可以放心地定义为静态常量复用

## 语法

+ 语法

  ```java
  DateTimeFormatter dtf = DateTimeFormatter.ofPattern();
  String str = dtf.format(日期对象);

  dtf.format(LocalDateTime.now()); // 2026年12月10日 08时47分32秒
  ```

## 常用模式字母-日期相关

+ DateTimeFormatter 的模式字母中，最常用的是 `y`（年）、 `M`（月）、`d`（日）、`H`（时）、`m`（分）、`s`（秒）
+ 但需要注意，在 Java 8+ 中，表示“年”更推荐使用 u 而非 y，因为 u 是纯年份（proleptic year），而 y 是纪元年（year-of-era），在跨公元前后时会有区别

  ```java
  字母   含义                       常用写法示例        输出示例
  u       年（推荐）                  uuuu                2026
  y       纪元年                      yyyy                2026
  M       月                          MM / MMM / MMMM     12 / Dec / December
  d       日                          dd                  09
  H       时（0-23）                  HH                  14
  h       时（1-12）                  hh                  02
  m       分                          mm                  30
  s       秒                          ss                  45
  S       毫秒/ fractional second     SSS                 123
  E       星期                        E / EEEE            Tue / Tuesday
  a       上午/下午                   a                   PM
  z       时区名                      z                   CST
  Z       时区偏移                    Z                   +0800
  X       时区偏移（ISO 8601）        XXX                 +08:00 或 Z
  ```

+ 关于 u 与 y

  + 日常格式化用 yyyy 和 uuuu 输出结果通常一致
  + 但 y 是“纪元年”（如公元 2026 年），u 是“年”（含公元前为负数）。如果业务不涉及公元前的日期，两者可互换；涉及历史日期时，u 更准确

+ 字母数量决定格式

  + 文本类（如 M、E、a）：少于 4 个字母用缩写（Dec、Tue），正好 4 个用全称（December、Tuesday）

  + 数字类（如 M、d、H）：数量表示最少位数，不足补零。例如 M 输出 12，MM 输出 12（若月份为 5，M 输出 5，MM 输出 05）

+ 时区偏移的常用选择

  + XXX：输出 +08:00 或 Z（UTC 时），是 ISO 8601 标准格式，最常用

  + Z：输出 +0800（无冒号）

  + z：输出时区名（如 CST），但名称依赖 Locale 和时区数据库，不如数字偏移稳定


  ```java
  // 标准日期时间
  DateTimeFormatter.ofPattern("uuuu-MM-dd HH:mm:ss")
  // 输出：2026-12-09 14:30:00

  // 带时区偏移（ISO 8601）
  DateTimeFormatter.ofPattern("uuuu-MM-dd'T'HH:mm:ssXXX")
  // 输出：2026-12-09T14:30:00+08:00

  // 中文日期
  DateTimeFormatter.ofPattern("uuuu年M月d日 EEEE", Locale.CHINA)
  // 输出：2026年12月9日 星期三
  ```
