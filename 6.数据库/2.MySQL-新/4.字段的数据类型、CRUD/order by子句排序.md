# order by 子句排序

## 语法

+ `order by` 指定排序的列，排序的列即可以是表中的列名，也可以是 select 语句后指定的列名

+ asc 升序（默认）、desc 降序

+ order by 子句应该位于 select 语句的结尾

  ```sql
  SELECT column1, column2 ...
      from table;
      order by column asc| desc, ...
  ```

+ 示例

  ```sql
  # 数学成绩 排序 默认从小到大
  SELECT * FROM `student` ORDER BY `math`;

  # 总分从高到底
  SELECT `name` , `chinese`, `english`, `math`, (`chinese` + `english` + `math`) as '总分'
      FROM `student` 
      ORDER BY `总分` desc; 

  # 查询 name为韩开头，总分从高到低排序
  SELECT `name` , `chinese`, `english`, `math`, (`chinese` + `english` + `math`) as '总分'
    FROM `student`
    WHERE `name` LIKE '韩%'
    ORDER BY `总分` desc; 
  ```


