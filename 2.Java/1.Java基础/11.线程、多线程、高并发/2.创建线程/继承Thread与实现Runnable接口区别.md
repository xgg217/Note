# 继承Thread 与 实现Runnable 接口区别

## 概述

+ 从 JAVA 的设计来看，通过继承Thread 或 实现 Runnable 接口 来创建线程本质上没有区别，从JDK帮助文档我们可以看到 Thread 类本身就实现了 Runnable 接口

+ 实现Runnable 接口的方式更加适合多个线程共享一个资源的情况，并且避免了单继承的限制

  ```java
  // 共享一个资源
  T3 t3 = new T3();

  new Thread(t3).start();
  new Thread(t3).start();
  ```
