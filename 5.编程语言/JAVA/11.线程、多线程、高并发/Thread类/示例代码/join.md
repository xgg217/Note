# join

## 示例1 继承 Thread 类

+ 主线程和子线程同时启动，当主线程执行到5的时候，让子线程执行完毕后，主线程再执行

  ```java
  class Join extends Thread {
      private int index = 0;

      @Override
      public void run() {
          while (true) {
              if (index == 20) {
                  break;
              }

              try {
                  System.out.println("子线程启动" + index);
                  Thread.sleep(1000);
              } catch (Exception e) {
                  // TODO: handle exception
                  System.out.println(e.getMessage());
                  System.out.println(Thread.currentThread().getName() + "被 interrupted 了");
              }

              index++;
          }
      }
  }

  Join join1 = new Join();
  join1.start();

  // 每隔1秒输出
  for (int i = 0; i < 20; i++) {
      try {
          System.out.println("mian线程启动" + i);
          Thread.sleep(1000);

          if (i == 5) {
              // 当执行5次后让渡给子线程，等子线程执行完毕后，自己再执行
              join1.join();
          }

      } catch (Exception e) {
          // TODO: handle exception

      }
  }

  //
  mian线程启动0
  子线程启动0
  mian线程启动1
  子线程启动1
  mian线程启动2
  子线程启动2
  子线程启动3
  mian线程启动3
  子线程启动4
  mian线程启动4
  子线程启动5
  mian线程启动5
  子线程启动6
  子线程启动7
  子线程启动8
  子线程启动9
  子线程启动10
  子线程启动11
  子线程启动12
  子线程启动13
  子线程启动14
  子线程启动15
  子线程启动16
  子线程启动17
  子线程启动18
  子线程启动19
  mian线程启动6
  mian线程启动7
  mian线程启动8
  mian线程启动9
  mian线程启动10
  mian线程启动11
  mian线程启动12
  mian线程启动13
  mian线程启动14
  mian线程启动15
  mian线程启动16
  mian线程启动17
  mian线程启动18
  mian线程启动19
  ```

## 示例2 实现 Runnable 接口

+ 主线程每隔1s输出，一共10次，当输出到 第五次的时候，启动子线程
+ 子线程每隔1s输出一次，等子线程执行完毕后，继续执行主线程

  ```java
  class Join2 implements Runnable {
      private int index = 0;

      @Override
      public void run() {
          while (true) {
              if (index == 11) {
                  break;
              }

              try {
                  System.out.println("子线程启动" + index);
                  Thread.sleep(1000);
              } catch (Exception e) {
                  // TODO: handle exception
                  System.out.println(e.getMessage());
              }

              index++;
          }
      }
  }

  Join2 join2 = new Join2();
  Thread thread1 = new Thread(join2);

  // 每隔1秒输入hi
  for (int i = 0; i < 10; i++) {
      try {
          System.out.println("mian线程启动" + i);
          Thread.sleep(1000);


          if (i == 5) {
              thread1.start(); // 启动子线程
              thread1.join();

              System.out.println("子线程执行完毕");
          }

      } catch (Exception e) {
          // TODO: handle exception

      }
  }
  System.out.println("main线程执行完毕");

  //
  mian线程启动0
  mian线程启动1
  mian线程启动2
  mian线程启动3
  mian线程启动4
  mian线程启动5
  子线程启动0
  子线程启动1
  子线程启动2
  子线程启动3
  子线程启动4
  子线程启动5
  子线程启动6
  子线程启动7
  子线程启动8
  子线程启动9
  子线程启动10
  子线程执行完毕
  mian线程启动6
  mian线程启动7
  mian线程启动8
  mian线程启动9
  main线程执行完毕
  ```



