# List 接口方法

## List 接口方法

+ List 接口方法

  ```java
  方法                        说明                              返回
  add(int, E)                     指定位置插入                    void
  get(int)                        按索引获取                      E
  set(int, E)                     替换指定位置                    旧值 E
  remove(int)                     按索引删除                      被删元素 E
  indexOf(Object)                 首次出现索引                    int
  lastIndexOf(Object)             最后出现索引                    int
  subList(int, int)               子列表视图                      List<E>
  sort(Comparator)                排序                            void
  replaceAll(UnaryOperator)       批量替换                        void
  listIterator()                  双向迭代器                      ListIterator<E>
  listIterator(int)               从指定位置开始的双向迭代器      ListIterator<E>
  of(...)                         创建不可变列表（静态）          List<E>
  copyOf(Collection)              创建不可变副本（静态）          List<E>
  ```

## 静态方法

+ `List.of(...)`

  + `List.of()`：创建空列表。

    ```java
    // 空列表
    List<String> empty = List.of();
    System.out.println("empty = " + empty);          // []
    ```

  + ` List.of(E e1)` 到 `List.of(E e1, ..., E e10)`：创建包含 1 到 10 个指定元素的列表。

    ```java

    // 1~10 个元素的重载
    List<String> one = List.of("A");
    List<String> three = List.of("A", "B", "C");
    System.out.println("one = " + one);              // [A]
    System.out.println("three = " + three);          // [A, B, C]
    ```

  + `List.of(E... elements)`：可变参数形式，支持任意数量元素或直接传入数组


    ```java
    // 可变参数形式（可直接传数组）
    String[] arr = {"X", "Y", "Z"};
    List<String> fromArray = List.of(arr);
    System.out.println("fromArray = " + fromArray);  // [X, Y, Z]
    ```

  + 禁止 null 元素：传入 null 会直接抛出 NullPointerException

    ```java
    // 不允许 null 元素
    try {
        List.of("A", null);
    } catch (NullPointerException e) {
        System.out.println("List.of 含 null 抛 NullPointerException");
    }
    ```

+ `List.copyOf(Collection)`

  ```java
  ArrayList<String> mutable = new ArrayList<>();
  mutable.add("A");
  mutable.add("B");

  List<String> copy = List.copyOf(mutable);
  System.out.println("copy = " + copy);            // [A, B]

  // 原集合后续修改，不影响副本
  mutable.add("C");
  System.out.println("mutable = " + mutable);      // [A, B, C]
  System.out.println("copy = " + copy);            // [A, B]

  // 副本本身不可变
  try {
      copy.add("D");
  } catch (UnsupportedOperationException e) {
      System.out.println("copy 不可修改");
  }
  ```

## 添加元素

+ `boolean add(E e)`  末尾追加

+ `void add(int index, Object ele)` 在index 位置插入 ele 元素

  ```java
  List<String> list = new ArrayList<String>();
  list.add("11");
  list.add("22");
  list.add(1,"小垃圾");

  System.out.println(list); // [11, 小垃圾, 22]
  ```

+ boolean addAll(Collection<? extends E> c) 末尾追加一批

+ oolean addAll(int index, Collection<? extends E> c) 指定位置插入一批

  ```java
  List<String> list = new ArrayList<String>();
  list.add("11");
  list.add("22");
  list.add(1,"小垃圾");

  List<String> list2 = new ArrayList<String>();
  list2.add("张飞");

  list.addAll(1,list2);
  System.out.println(list); // [11, 张飞, 小垃圾, 22]
  ```

## 删除元素

+ `boolean remove(Object o)`  删除第一个匹配的元素（继承自 Collection）

+ `E remove(int index)` 删除指定索引元素并返回

+ `boolean removeAll(Collection<?> c)`  删除与给定集合的交集

+ `boolean retainAll(Collection<?> c)`  仅保留与给定集合的交集

+ `void clear()`  清空

+ `default boolean removeIf(Predicate<? super E> filter)` 按条件删除（Java 8+）

## 查询与访问

+ `E get(int index)` 按索引取元素

+ `int size()`  元素个数

+ boolean isEmpty()	是否为空

+ boolean contains(Object o)	是否包含某元素

+ boolean containsAll(Collection<?> c)  是否包含给定集合全部元素

+ `int indexOf(Object o)` 首次出现索引，无则 -1

  ```java

  ```

+ int lastIndexOf(Object o) 最后出现索引，无则 -1

## 修改 / 替换

+ `E set(int index, E element)` 替换指定位置，返回旧值

  + 如果给出的 index 不存在，则抛出错误

+ default void replaceAll(UnaryOperator<E> operator)  对每个元素应用函数替换（Java 8+）

+ default void sort(Comparator<? super E> c)  排序（Java 8+）

## 视图与子列表

+ `List<E> subList(int fromIndex, int toIndex)` 返回 `[)` 区间视图（非拷贝）

  ```java
  System.out.println(list); // [11, 小垃圾, 22]
  List list3 = list.subList(0,2);
  System.out.println(list3); // [11, 小垃圾]
  ```

