# 修改 Update

## 概述

+ `UPDATE` 语法可以用新值更新原有表行中的各列
+ `SET` 子句只是要修改哪些列和要给予哪些值
+ `WHERE` 子句指定应更新那些行

  + 如果没有 `WHERE` 子句，则更新所有的行

+ 如果需要修改多个字段，可以通过 set 字段1=值1, 字段2=值2 ...

  ```sql
  UPDATE `goods` 
      SET `price` = `price` + 100, `id` = 80
      WHERE `goods_name` = '小刚刚';
  ```

## 语法

+ 用于修改表中的数据

  ```sql
  UPDATE table_name
      SET col_name=expr1 [, col_name2=expr2 ...]
      [WHERE where_definition]
  ```

+ 示例

  ```sql
  # 该表的 price 字段的值全部设置为 100
  UPDATE `goods` SET `price` = 100;
  ```

  ```sql
  # 将 名字为 小刚刚 的 price 的值设置为 300
  UPDATE `goods` SET `price` = 300 WHERE `goods_name` = '小刚刚';
  ```
  
  ```sql
  # 将 名字为 小刚刚 的 price 的值在原基础上+100
  UPDATE `goods` 
      SET `price` = `price` + 100
      WHERE `goods_name` = '小刚刚';
  ```
