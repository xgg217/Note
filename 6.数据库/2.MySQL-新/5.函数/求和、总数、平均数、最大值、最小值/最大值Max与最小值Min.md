# 最大值Max 与 最小值Min

## 最大值 Max

+ Max 函数返回满足 where 条件的一列的最大值
+ 仅对数值有效，否则报错

  ```sql
  SELECT max(列名) from table_name
    [WHERE where_definition];
  ```

+ 示例

  ```sql
  # 最高分
  SELECT MAX(`chinese`) FROM `student`;
  
  # 总分最高
  SELECT MAX(`chinese` + `english` + `math`)  FROM `student`;
  ```

## 最小值 Min

+ Min 函数返回满足 where 条件的一列的最小值
+ 仅对数值有效，否则报错

 ```sql
 SELECT min(列名) from table_name
   [WHERE where_definition];
 ```

+ 示例

  ```sql
  # 最低分
  SELECT MIN(`chinese`) FROM `student`;
  
  # 总分最低
  SELECT MIN(`chinese` + `english` + `math`)  FROM `student`;
  ```
