# Calendar 类 日历

## 概述

+ Calendar 类是一个抽象类

  ```java
  public abstract class Calendar implements Serializable, Cloneable, Comparable<Calendar> {}
  ```

+ 他为特定瞬间与一组诸如 YEAR、MONTH、DAY_OF_MONTH、HOUR 等日历字段之间的转换提供了一些方法
+ 并为操作日历字段（例如获得下星期的日期）提供了一些方法

+ 它主要用于替代 Date 类进行日期时间的字段级操作和运算，但同样存在设计上的缺陷
