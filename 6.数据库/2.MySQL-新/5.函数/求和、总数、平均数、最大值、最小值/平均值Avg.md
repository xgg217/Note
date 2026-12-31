# 平均值 avg

## 概述

+ AVG 函数返回满足where 条件一列的平均值
+ 仅对数值有效，否则报错

  ```sql
  SELECT avg(列名) {, avg(列名)} from table_name
    [WHERE where_definition];
  ```

+ 示例

  ```sql
  # 数学平均分
  SELECT AVG(`math`) FROM `student`;
  
  # 总平均分
  SELECT AVG(`chinese` + `english` + `math`) FROM `student`;
  ```
