# @Target

## 概述

+ 用于修饰 Annotation 定义
+ 用于指定被修饰的 Annotation 能用于修饰哪些程序元素

  ```java
  @Target(ElementType.METHOD)
  @Retention(RetentionPolicy.SOURCE)
  public @interface Override {
  }
  ```

  ```java
  @Documented
  @Retention(RetentionPolicy.RUNTIME)
  @Target(value={CONSTRUCTOR, FIELD, LOCAL_VARIABLE, METHOD, PACKAGE, MODULE, PARAMETER, TYPE})
  public @interface Deprecated {

      String since() default "";

      boolean forRemoval() default false;
  }
  ```

## 值

+ TYPE 类

+ FIELD

+ METHOD

+ PARAMETER

+ CONSTRUCTOR

+ LOCAL_VARIABLE

+ ANNOTATION_TYPE

+ PACKAGE

+ TYPE_PARAMETER

+ TYPE_USE

+ MODULE

+ RECORD_COMPONENT
