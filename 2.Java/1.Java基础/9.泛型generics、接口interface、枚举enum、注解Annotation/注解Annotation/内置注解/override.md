# @override

## 概述

+ 限定某个方法是重写父类方法（从编译层面验证），该注解只能用于方法

+ 写了 `@Override` 注解，编译器就会去检查该方法是否真的重写了该方法

  + 如果确实重写了，则编译通过
  + 如果没有构成重写，则编译错误

  ```java
  class Father {
      public void fly() {
          System.out.println("方法");
      }
  }

  class Son extends Father {

      // 重写了父类（或超类）的方法
      // 如果没有写 @Override 还是重写了
      // 写了 @Override 注解，编译器就会去检查该方法是否真的重写了该方法
      //      如果确实重写了，则编译通过
      //      如果没有构成重写，则编译错误
      @Override
      public void fly() {
          System.out.println("重写");
      }
  }
  ```

## @override 源码

+ 源码

  ```java
  // @interface 表示一个 注解类
  @Target(ElementType.METHOD)
  @Retention(RetentionPolicy.SOURCE)
  public @interface Override {
  }
  ```
