# BigInteger 任意精度整数

## 概述

+ 基本类型 long 最大约 9.22×10¹⁸，超出即溢出
+ BigInteger 理论上只受内存限制，可表示任意大小的整数

## 创建

+ 创建

  ```java
  BigInteger.valueOf(123L) — 从 long 转换，最常用；

  new BigInteger("12345678901234567890") — 从字符串解析
  ```

## 运算

+ 不可变类，所有运算返回新对象，原对象不变

  ```java
  BigInteger a = new BigInteger("100");
  BigInteger b = new BigInteger("30");
  a.add(b);        // 130
  a.subtract(b);   // 70
  a.multiply(b);   // 3000
  a.divide(b);     // 3（整除，丢弃余数）
  a.remainder(b);  // 10
  a.pow(3);        // 1000000
  a.compareTo(b);  // 1（a>b 返回正数，相等返回 0）
  ```

+ 注意除法是向零取整，与 Java 整数除法行为一致
