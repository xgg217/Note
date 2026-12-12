# lambda 表达式

## 概述

+ Lambda 表达式是 Java 8 引入的核心特性，本质是匿名函数——把“一段行为”当作值传递，而不用像以前那样创建匿名类。它是 Java 支持函数式编程的基础

## 基本语法

+ `(参数列表) -> { 方法体 }`

  ```java
  形式              示例                                      说明
  无参                () -> 42                                  返回 42
  单参（可省括号）    x -> x * 2                                参数类型由上下文推断
  多参                (a, b) -> a + b
  带类型              (int a, int b) -> a + b                   可显式写类型
  块体                x -> { int y = x * 2; return y; }         多条语句需 {} 和 return
  表达式体            x -> x * 2                                单表达式可省 return 和 {}
  ```

## 函数式接口：Lambda 的类型

+ Lambda 本身没有类型，它必须赋值给一个函数式接口（只有一个抽象方法的接口）。编译器根据目标类型推断参数和返回值

+ 常用内置函数式接口（java.util.function）：

  ```java
  接口                  抽象方法                  用途
  Function<T,R>           R apply(T)                转换
  Consumer<T>             void accept(T)            消费，无返回
  Supplier<T>             T get()                   提供，无参
  Predicate<T>            boolean test(T)           判断
  BiFunction<T,U,R>       R apply(T,U)              双参转换
  Comparator<T>           int compare(T,T)          比较（自定义函数式接口）
  ```

  ```java
  Function<String, Integer> len = s -> s.length();
  Predicate<String> empty = s -> s.isEmpty();
  Consumer<String> print = System.out::println;
  Supplier<Double> rand = () -> Math.random();
  ```
