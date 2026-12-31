# INSERT 添加

## 概述

+ INSERT 是 MySQL 中向表里添加新行的语句

## 基本语法 INSERT ... VALUES

+ 指定列插入

  ```sql
  INSERT INTO 表名 (列1, 列2, 列3) VALUES (值1, 值2, 值3);
  ```

+ 一次插入多行

  ```sql
  INSERT INTO tbl_name (a,b,c) VALUES(1,2,3), (4,5,6), (7,8,9);
  ```

### INSERT ... SET

+ 以“列=值”的形式插入，可读性较好

  ```sql
  INSERT INTO 表名 SET 列1 = 值1, 列2 = 值2;
  ```

+ 示例

  ```sql
  INSERT INTO `goods` SET id = 10, `goods_name` = '小刚刚',  `price` = 10.0;
  ```

### INSERT ... SELECT

+ 将查询结果插入表中

  ```sql
  INSERT INTO 目标表 (列1, 列2) SELECT 列A, 列B FROM 源表 WHERE 条件;
  ```

### INSERT IGNOR

+ 遇到重复键等错误时忽略该行并继续，而不是中止语句

  ```sql
  INSERT IGNORE INTO 表名 (列1) VALUES (值1);
  ```

## 注意事项

+ 插入的数据应与字段的数据类型相同

  + 比如把 'adb' 插入到 int 类型中会报错

+ 数据的长度应在列的规定范围内

  + 比如不能将长度为80的字符串加入到长度为 40 的列中

+ 在 values 中列出的数据位置必须与被加入的列的排列位置相对应


+ 字符和日期型数据应包含在单引号中

  ```sql
  -- 字符型
  SELECT * FROM users WHERE name = '张三';

  -- 日期型
  SELECT * FROM orders WHERE order_date = '2024-01-15';
  SELECT * FROM orders WHERE created_at = '2024-01-15 10:30:00';
  ```

+ 列可以插入空值（前提是该字段允许为空） `insert into table value(null)`

+ 如果是给表中的所有字段添加数据，可以不写前面的字段名称

  ```sql
  # 原写法 前提是当前表只有这三列数据
  INSERT INTO `goods` (id, goods_name, price) VALUES(40, '手机', 20);
  
  # 现在
  INSERT INTO `goods` VALUES(40, '手机', 20);
  ```

+ 如果某个列没有指定 `NOT NULL` ，那么当添加数据时没有给定值，则会默认给 `null`

  ```sql
  INSERT INTO `goods` (id, `goods_name`) VALUES (30, "格力");
  ```

+ 默认值的使用，当不给某个字段值时，如果有默认值就会添加默认值，否则报错
