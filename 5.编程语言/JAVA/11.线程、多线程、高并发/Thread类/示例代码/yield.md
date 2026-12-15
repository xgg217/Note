# yield

## 示例1

+ 主线程和子线程同时启动，当主线程执行到5的时候，让子线程执行完毕后，主线程再执行

+ 如果资源充足可能不会有效果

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
              Thread.yield();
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
  mian线程启动5
  子线程启动5
  子线程启动6
  mian线程启动6
  mian线程启动7
  子线程启动7
  子线程启动8
  mian线程启动8
  子线程启动9
  mian线程启动9
  mian线程启动10
  子线程启动10
  子线程启动11
  mian线程启动11
  子线程启动12
  mian线程启动12
  mian线程启动13
  子线程启动13
  mian线程启动14
  子线程启动14
  mian线程启动15
  子线程启动15
  子线程启动16
  mian线程启动16
  子线程启动17
  mian线程启动17
  mian线程启动18
  子线程启动18
  mian线程启动19
  子线程启动19
  ```

