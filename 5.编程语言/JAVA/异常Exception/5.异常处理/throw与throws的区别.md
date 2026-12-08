# throw 与 throws 的区别

## 概述

+ throw

  ```java
  public static void main(String[] args) {
      // 自定义异常
      throw new AgeException("年龄需要在 18-120 之间");

      // 使用系统提供的
      throw new RuntimeException("年龄需要在 18-120 之间");
  }
  ```

+ throws

  ```java
  public static void f3() throws FileNotFoundException {
      // ...
  }
  ```
