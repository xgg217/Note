# 删除 Delete

## 语法

+ 如果不使用 `WHERE` 子句，将删除表中所有数据
+ Delete 语句不能删除某一列的值（可使用 `update` 设为 `null` 或 `''` ）
+ 使用  Delete 语句 仅删除记录，不删除表本身

  ```sql
  DELETE FROM table_name
      [WHERE where_definition]
  ```

+ 示例

  ```sql
  # 删除 goods_name 为 '格力' 的行
  DELETE FROM `goods` WHERE `goods_name` = '格力';
  ```
