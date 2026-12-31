# 合计 SUM

## 概述

+ SUM函数返回满足 where 条件的行总和
+ 仅对数值有效，否则报错

  ```sql
  SELECT sum(列名) {, sum(列名)} from table_name
    [WHERE where_definition];
  ```

+ 示例

  ```sql
  # 数学成绩总和
  SELECT SUM(`math`) as '数学总和' FROM `student`;
  
  # 语文 数学 英语 各科总和
  SELECT SUM(`chinese`) as '数学总和', SUM(`english`), SUM(`math`) FROM `student`;
  
  # 统计 语文 英语 数学 的成绩总和
  SELECT SUM(`chinese` + `english` + `math`) as '各科总和' FROM `student`;
  
  # 语文平均分
  SELECT (SUM(`chinese`) / COUNT(*)) as '语文平均分' FROM `student`;
  ```
