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
