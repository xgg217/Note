# @suppresswarnings

## 概述

+ 抑制编译器警告，它告诉编译器忽略特定类型的警告信息

+ 当我们不希望看到这些警告的时候，就可以使用 suppresswarnings 注解来抑制警告信息



+ `{""}` 取值是字符串数组，可同时抑制多个警告

  ```java
  @SuppressWarnings({"unchecked", "rawtypes"})
  public void myMethod() { ... }
  ```

## 作用范围

+ 可标注在：类、方法、字段、参数、局部变量、构造器等位置

  ```java
  // 1. 方法级别
  @SuppressWarnings("unchecked")
  public List<String> getList() {
      return (List<String>) someObject;
  }

  // 2. 字段级别
  @SuppressWarnings("unused")
  private int tempValue;

  // 3. 局部变量级别
  public void test() {
      @SuppressWarnings("unused")
      int x = 10;
  }

  // 4. 类级别
  @SuppressWarnings("serial")
  public class MyClass implements Serializable { ... }
  ```

## 常用警告类型

+ 常用警告类型

  ```
  值                    说明
  all                         抑制所有警告（不推荐）
  boxing                      抑制与封装/拆装作业相关的警告
  cast                        不必要的强制类型转换
  dep-ann                     废弃注解相关
  deprecation                 使用了已废弃（@Deprecated）的 API
  fallthrough                 switch 中缺少 break
  finally                     finally 块不能正常完成
  hiding                      抑制与隐藏变数的区域变数相关的警告
  incomplete-switch           抑制与 switch 陈述式（enum case）中遗漏项目相关的警告
  javadoc                     抑制与 javadoc 相关的警告
  nls                         抑制与非 nls 字串文字相关的警告
  rawtypes                    使用原始类型（如 List 而非 List<String>）  **
  serial                      可序列化类缺少 serialVersionUID
  null                        空指针相关分析警告
  path                        类路径相关警告
  static-access               通过实例访问静态成员
  restriction                 使用了受限 API
  static-method               抑制与可能宣告为 static 的方法相关的警告
  super                       抑制与置换方法相关但不含 super 呼叫的警告
  synthetic-access            抑制与内部类别的存取未最佳化相关的警告
  saync-override              抑制因为置换同步方法而遗漏同步化的警告
  unchecked                   未检查的类型转换（泛型相关最常见） **
  unqualified-field-access    抑制与阑尾存取不合格相关的警告
  unused                      未使用的变量、方法、导入（IDEA 等 IDE 特有）  **

  注：unused 等部分值是 IDE（Eclipse/IntelliJ） 支持，而非 javac 标准
  ```

## 最佳实践

+ 尽量缩小作用范围：优先用在方法或局部变量上，而不是整个类。

+ 避免 @SuppressWarnings("all")：会隐藏真正需要关注的警告。

+ 写明原因：抑制 unchecked 时，最好注释说明为何安全。

+ @SuppressWarnings 不能用于包声明（Java 规范不允许）


  ```java
  @SuppressWarnings("unchecked")  // 该转换是安全的，因为已校验类型
  public <T> T cast(Object obj) {
      return (T) obj;
  }
  ```

## 注意事项

+ 它是编译期提示，不影响运行时行为。

+ 抑制的是警告，错误（error）无法被抑制

+ 不同编译器（javac / ECJ / IDE）支持的警告名不完全一致，跨环境时应以 javac 支持的为准
