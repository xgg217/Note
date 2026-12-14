# 实现 Runnable 接口，重写 run 方法

## 概述

+ java 是单继承，在某些情况下一个类可能已经继承了某个父类，这时再用继承 Thread 类方法来创建线程显然不可能了

+ java 提供了另外一个方式创建线程，就是通过实现 Runnable 接口来创建线程

## 基本使用

+ 基本使用

  ```java
  class T2 implements Runnable {
      @Override
      public void run() {
        //
      }
  }

  T2 t21 = new T2();
  Thread thread1 = new Thread(t21);
  thread1.start();
  ```

+ 模拟实现

  ```java
  // 线程代理类（模拟了一个极简的 Thread 类
  class ThreadProxy implements Runnable {
      private Runnable target = null;

      public ThreadProxy(Runnable target) {
        this.target = target;
      }

      public void start() {
        start0();
      }

      private void start0() {
        run();
      }

      @Override
      public void run() {
          if(target != run) {
              target.run();
          }
      }
  }

  class Tiger implements Runnable{
      @Override
      public void run() {}
  }

  Tiger t = new Tiger(); // 实现了 Runnable
  new ThreadProxy(t).start();
  ```

## 示例

+ 示例

  ```java
  class T2 implements Runnable {
      int index = 0;

      @Override
      public void run() {
          while (true) {
              index++;
              System.out.println("🐕汪汪叫" + index + Thread.currentThread().getName());
              try {
                  Thread.sleep(1000);
              } catch (Exception e) {

              }

              if (index == 8) {
                  break;
              }

          }
      }
  }

  T2 t21 = new T2();
  Thread thread1 = new Thread(t21);
  thread1.start();
  ```
