# Synchronized 使用方法

## 方式1 修饰实例方法

+ 修饰实例方法

  ```java
  public synchronized void method() {
      // 锁对象是当前实例 this
      // 需要被同步的代码
  }

  // 等价于：
  public void method() {
      synchronized (this) { ... }
  }
  ```

## 方式2 修饰静态方法

+ 修饰静态方法

  ```java
  public static synchronized void method() {
      // 锁对象是当前类的 Class 对象
  }

  // 等价于：
  synchronized (MyClass.class) { ... }
  ```

## 方式3 修饰代码块

+ 修饰代码块

  ```java
  synchronized (lockObject) {
      // 锁对象是 lockObject
      // 需要被同步的代码
  }
  ```

## 示例

+ 示例

  ```java
  class SellTicket02 implements Runnable {
      public int ticktNum = 100;
      private boolean loop = true;

      // 在同一时刻只能有一个线程执行 run 方法
      public synchronized void sell() {

          if (ticktNum <= 0) {
              loop = false;
              return;
          }

          System.out.println("🐕汪汪叫" + ticktNum + Thread.currentThread().getName());
          try {
              Thread.sleep(50);
          } catch (Exception e) {
              e.printStackTrace();
          }
          ticktNum--;

      }


      @Override
      public void run() {
          while (loop) {
              sell(); // 同步方法
          }
      }
  }

  SellTicket02 t3 = new SellTicket02();
  new Thread(t3).start();
  new Thread(t3).start();
  new Thread(t3).start();
  ```
