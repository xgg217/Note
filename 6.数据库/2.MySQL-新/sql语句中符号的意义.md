# 符号的意义

## 注释 #

+ 注释sql

## 反引号 ``

+ 作用：为了规避关键字

  ```sql
  # 执行失败 因为 create 是关键字
 CREATE DATABASE create;
 
 # 解决办法 使用 ``
  CREATE DATABASE `create`;
  ```
