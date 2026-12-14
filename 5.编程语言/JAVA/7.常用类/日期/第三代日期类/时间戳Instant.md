# 时间戳 Instant

## 概述

+ 类似于 Date
+ 提供了一系列和Date类转换的方式

## 获取时间戳

+ 获取时间戳

  ```java
  Instant now = Instant.now(); // 2026-12-10T01:43:45.127674300Z
  ```

## Instant --> Date

+ `Date date = Date.from(instant)`

## Date --> Instant

+ `Instant instant = date.toInstant()`;
