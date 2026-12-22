# Enum 实现接口

## 概述

+ 使用 enum 关键字后就不能再继承其他类了，因为 enum 会隐式继承 Enum 类，而 Java 是单继承机制

+ 枚举类和普通类一样可以实现接口

  ```java
  enum 类名 implements 接口1, 接口2 {

  }
  ```

  ```java
  interface AA {
      public void playing();
  }

  enum Sea implements AA {
      CLASSICISM;

      @Override
      public void playing() {
          System.out.println("12");
      }
  }

  Sea.CLASSICISM.playing();
  ```
