# where 子句的运算符

## 比较运算符

+ `>` `<` `<=` `>=` `=`

  ```sql
  # 查询名字为 赵云 的成绩
  SELECT `name` , `chinese`, `english`, `math` FROM `student`
      WHERE `name` = '赵云';

  # 查询英语成绩大于90的人
  SELECT `name` , `english` FROM `student`
      WHERE `english` > 90;

  # 查询英语成绩大于
  SELECT * FROM `student`
      WHERE (english > chinese);
  ```

+ `<>` `!=` 不等于

+ `BETWEEN ...AND...` 显示在某一区间的值(左右都是闭区间)

  ```sql
  # 查询英语分数在 80-90之间的人
  SELECT * FROM `student`
      WHERE english BETWEEN 80 AND 90;
  ```

+ `IN(set)` 现在在 in 列表中的值，例如 in(100,200)
  
  ```sql
  # 查询数学分数为 89，90，91的人
  SELECT * FROM `student`
      WHERE math IN(89,90,91);
  ```

+ `LIKE '张pattern'` 模糊查询
+ `NOT LIKE ''` 模糊查询

  ```sql
  # 查询名字是 张 开头的
  SELECT * FROM `student`
      WHERE `name` LIKE '张%';
  
  # 查询 名字是 江 结尾的
  SELECT * FROM `student`
      WHERE `name` LIKE '%江';
  ```

+ `IS NULL` 判断是否为空

## 逻辑运算符

+ `and` 多个条件同时成立

  ```sql
  # 查询math 大于60，并且 id 大于90的学生成绩
  SELECT * FROM `student` WHERE math > 60 AND id > 4;
  ```

+ `or` 多个条件任一成立

  ```sql
  # 查询 数学>80, 语文 > 80 的人
  SELECT * FROM `student`
      WHERE math > 80 OR chinese > 80;
  ```

+ `not` 不成立 例如 where not(salary > 100)

## 示例

+ 查询总分大于 200的人

  ```sql
    SELECT `name` , `chinese`, `english`, `math`, (chinese + english + math) as '总分'
    FROM `student`
    WHERE (chinese + english + math) > 200;
  ```

+ 英语成绩大于 语文成绩

