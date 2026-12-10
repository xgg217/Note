# List 接口方法

## List 特有方法

+ List 特有方法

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

##  添加元素

+ boolean add(E e)  末尾追加

+ `void add(int index, Object ele)` 在index 位置插入 ele 元素

  ```java

  ```

+ boolean addAll(Collection<? extends E> c) 末尾追加一批

+ oolean addAll(int index, Collection<? extends E> c) 指定位置插入一批

## 删除元素

+ `boolean remove(Object o)`  删除第一个匹配的元素（继承自 Collection）

+ `E remove(int index)` 删除指定索引元素并返回

+ `boolean removeAll(Collection<?> c)`  删除与给定集合的交集

+ `boolean retainAll(Collection<?> c)`  仅保留与给定集合的交集

+ `void clear()`  清空

+ `default boolean removeIf(Predicate<? super E> filter)` 按条件删除（Java 8+）

## 查询与访问

+ E get(int index)	按索引取元素

+ int size()	元素个数

+ boolean isEmpty()	是否为空

+ boolean contains(Object o)	是否包含某元素

+ boolean containsAll(Collection<?> c)	是否包含给定集合全部元素

+ int indexOf(Object o)	首次出现索引，无则 -1

+ int lastIndexOf(Object o)	最后出现索引，无则 -1

## 修改

+ E set(int index, E element)	替换指定位置，返回旧值

+ default void replaceAll(UnaryOperator<E> operator)	对每个元素应用函数替换（Java 8+）

+ default void sort(Comparator<? super E> c)	排序（Java 8+）

## 视图与子列表

+ `List<E> subList(int fromIndex, int toIndex)` 返回区间视图（非拷贝）



