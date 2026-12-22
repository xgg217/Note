# List 遍历

## 方式1 Iterator

+ code

  ```java
  List<String> list = new ArrayList<String>(List.of("11","22","33"));

  Iterator<String> iterator = list.iterator();
  while (iterator.hasNext()) {
      Object next =  iterator.next();
      System.out.println(next);
  }
  ```

## 增强 for

  ```java
  List<String> list = new ArrayList<String>(List.of("11","22","33"));

  for (Object o : list) {
      System.out.println(o);
  }
  ```

## for

  ```java
  List<String> list = new ArrayList<String>(List.of("11","22","33"));
  for (int i = 0; i < list.size(); i++) {
      System.out.println(list.get(i));
  }
  ```
