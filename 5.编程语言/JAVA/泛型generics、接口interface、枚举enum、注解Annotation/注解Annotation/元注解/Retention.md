# @Retention 注解

## 概述

+ 只能修饰一个 Annotation 定义
+ 用于指定该 Annotation 可以保留多长时间
+ `@Retention` 包含一个 RetentionPolicy 类型的成员变量

##  值

+ 使用 @Retention 时必须为该 value 成员变量指定值

  + `RetentionPolicy.SOURCE` 编译器使用后，直接丢弃这种策略的注解

  + `RetentionPolicy.CLASS` 编译器将把注解记录在 class 文件中，当运行 java 程序时， JVM 不会保留注解 *默认值*

  + `RetentionPolicy.RUNTIME` 编译器将把注解记录在 class 文件中，当运行 Java 程序时，JVM会保留注释，程序可以通过反射获取该注释

  ![alt text](images/作用时间.png)
