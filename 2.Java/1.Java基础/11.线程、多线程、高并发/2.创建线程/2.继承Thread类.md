# 继承 Thread 类,重写 run 方法

## 概述

+ Thread 类

  ```java
  public class Thread implements Runnable {
    ...

    // 也是重新了Runnable 接口的 run方法
    @Override
    public void run() {
        Runnable task = holder.task;
          if (task != null) {
              Object bindings = scopedValueBindings();
              runWith(bindings, task);
          }
    }
    ...
  }
  ```

+ 当一个类继承了 Thread 类，该类就可以当做线程使用

  ```java
  class Cat  extends Thread {}
  ```

+ 我们会重新 run 方法，写上自己的业务代码

  + Thread 类的 run 方法也是重写了接口 Runnable 的方法

## 解释

+ 当 main 线程启动了一个子线程，主线程不会阻塞，会继续执行
+ 这时主线程和子线程是交替执行

  + 主线程结束不影响子线程的执行

  ![alt text](images/开启线程.png)

## 示例

+ 示例

  ```java
  class Cat extends Thread {
      int index = 1;

      // 重写run方法，写自己的业务
      @Override
      public void run() {
          while (true) {

              System.out.println("我是小猫猫" + index);

              // 休眠 1秒
              try {

                  Thread.sleep(1000);
              } catch (Exception e) {
                  System.out.println(e.getMessage());
              }

              if (index == 8) {
                  break; // 退出循环，线程退出
              } else {
                  index++;
              }
          }

      }
  }

  Cat cat1 = new Cat();
  cat1.start(); // 启动线程

  // 不能直接执行run方法，因为 run 方法就是一个普通的方法，没有真正的启动一个线程，只是在当前 线程执行一个函数
  cat1.run();
  ```


