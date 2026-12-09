# DateTimeFormatter

## DateTimeFormatter 格式日期类

+ 用于格式化（日期时间对象 → 字符串）和解析（字符串 → 日期时间对象）的核心类
+ 它是 SimpleDateFormat 的现代替代品，不可变且线程安全，可以放心地定义为静态常量复用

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
