# List对比

## ArrayList vs LinkedList vs Vector

+ 对比

  ```java
  特性            ArrayList               LinkedList            Vector
  底层结构           动态数组               双向链表              动态数组
  随机访问           O(1)                   O(n)                  O(1)
  头部插入/删除      O(n)                   O(1)                  O(n)
  线程安全           否                     否                    是（方法同步）
  适用场景           读多写少、随机访问     频繁头尾增删          遗留代码，不推荐新用
  ```

+ 绝大多数场景用 ArrayList；
+ 只有频繁在头部插入/删除、或把列表当队列/栈用时才考虑 LinkedList（但 ArrayDeque 通常更优）
+ Vector 已过时
