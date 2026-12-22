# BigDecimal 任意精度十进制小数

## 概述

+ double 的经典问题：0.1 + 0.2 结果是 0.30000000000000004，因为二进制无法精确表示 0.1
+ BigDecimal 用十进制存储，可精确表示

## 创建

+ 创建

  ```java
  new BigDecimal(0.1);          // 0.1000000000000000055511151231257827...
  new BigDecimal("0.1");        // 精确的 0.1 ✓
  BigDecimal.valueOf(0.1);      // 内部走 Double.toString，也精确 ✓
  ```

## 运算

+ 运算：不可变，需用方法返回新对象

  ```java
  BigDecimal x = new BigDecimal("1.0");
  BigDecimal y = new BigDecimal("3.0");
  x.add(y);       // 4.0
  x.subtract(y);  // -2.0
  x.multiply(y);  // 3.00（scale 会累加）
  x.divide(y);    // 除不尽会抛 ArithmeticException！
  ```

+ 除法必须指定舍入，因为 1/3 是无限循环小数，无法精确表示：

  + 常用 RoundingMode ：`HALF_UP`（四舍五入）、` HALF_EVEN` （银行家舍入，财务推荐）、 `DOWN` （截断）、 `CEILING`  、 `FLOOR`

  ```java
  x.divide(y, 10, RoundingMode.HALF_UP);  // 0.3333333333
  ```
