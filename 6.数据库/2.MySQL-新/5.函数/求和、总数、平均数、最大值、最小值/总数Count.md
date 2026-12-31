# 合计 / 统计函数

## Count 返回行的总数

+ Count 返回已结果的行数
+ 仅对数值有效，否则报错

  ```sql
  SELECT COUNT(*) | COUNT(列名) FROM tablen_name
      [WHERE where_definition]
  ```

+ 示例

  ```sql
  # 查询有多少条
  SELECT COUNT(*) FROM `student`;
  
  # 查询数学成绩大于90的学生
  SELECT COUNT(*)
    FROM `student`
    WHERE `math` >= 90;
  
  # 查询成绩大于250的学生
  SELECT COUNT(*)
    FROM `student`
    WHERE (`chinese` + `english` + `math`) >= 250;
  ```

## COUNT(*) 与 COUNT(列名) 区别

+ `COUNT(*)` 返回满足条件的记录的行数，它不会忽略任何行，即使某行所有列的值都是 `NULL`，也会被计入
+ `COUNT(列名)`返回指定列中值不为 `NULL` 的行数。如果某行的该列值为 `NULL`，这一行就不会被统计

  ```
  # 数据
  name  age
  a      14
  b      NULL
  c      17
  d      NULL
  
  COUNT(*) 的结果是 4（统计所有行）
  COUNT(age) 的结果是 2（只统计 age 不为 NULL 的行）
  ```
