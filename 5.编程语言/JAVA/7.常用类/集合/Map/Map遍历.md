# Map 遍历

## 概述

  ![alt text](images/遍历.png)

## 方式1 containsKey 查找键是否存在

+ `boolean containsKey(Object key);`

  + 参数类型是 Object（不是 K），因为可以传入任意对象做检查

  + 返回 true 表示存在该键的映射，否则返回 false

  ```java
  Map<String, Integer> map = new HashMap<>();
  map.put("apple", 3);

  map.containsKey("apple");   // true
  map.containsKey("banana");  // false
  map.containsKey(null);      // HashMap 中，若存过 null 键则 true，否则 false
  ```

+ 核心用途：区分"键不存在"与"值为 null"

  ```java
  Map<String, String> map = new HashMap<>();
  map.put("a", null);   // 键存在，值为 null

  map.get("a");              // null
  map.get("b");              // null  ← 两者无法区分

  map.containsKey("a");      // true
  map.containsKey("b");      // false  ← 用 containsKey 区分
  ```

+ 正确的"取值"模式：

  ```java
  if (map.containsKey(key)) {
      String value = map.get(key);  // 可能为 null，但键确实存在
  } else {
      // 键不存在
  }
  ```

## 方式2 keySet 获取所有的键

+ code

  ```java
  Map<Object, Object> hashMap = new HashMap<>();
  hashMap.put("邓超", "孙俪");
  hashMap.put("王宝强", "马蓉");
  hashMap.put("宋喆", "马蓉");
  hashMap.put("刘令博", null);
  hashMap.put(null, "刘亦菲");
  hashMap.put("鹿晗", "关晓彤");

  Set keys = hashMap.keySet();
  System.out.println(keys); // [邓超, 宋喆, 刘令博, null, 王宝强, 鹿晗]

  // 方式1 增强 for
  for (Object key :keys) {
      System.out.println(key); // key
      System.out.println(hashMap.get(key)); // 获取 value
  }

  // 方式2 迭代器
  Iterator iterator = keys.iterator();
  while (iterator.hasNext()) {
      Object key = iterator.next();
      System.out.println(key); // key
      System.out.println(hashMap.get(key)); // 获取 value
  }
  ```

## 方式3 entrySet 获取所有关系 k-v

+ code

  ```java
  Map<Object, Object> hashMap = new HashMap<>();
  hashMap.put("邓超", "孙俪");
  hashMap.put("王宝强", "马蓉");
  hashMap.put("宋喆", "马蓉");
  hashMap.put("刘令博", null);
  hashMap.put(null, "刘亦菲");
  hashMap.put("鹿晗", "关晓彤");

  Set<Map.Entry<Object, Object>> entries = hashMap.entrySet();

  // 方式1 增强 for
  for (Map.Entry<Object, Object> entry :entries) {
      System.out.println(entry.getKey()); // 获取 key
      System.out.println(entry.getValue()); // 获取 value
  }

  // 方式2 迭代器
  Iterator<Map.Entry<Object, Object>> iterator = entries.iterator();
  while (iterator.hasNext()) {
      Map.Entry<Object, Object> entry =  iterator.next();
      System.out.println(entry.getKey());
      System.out.println(entry.getValue());
  }
  ```

## 方式4 values() 获取所有的值

+ values() 返回值可以使用 Collection 的遍历方法

  ```java
  Map<Object, Object> hashMap = new HashMap<>();
  hashMap.put("邓超", "孙俪");
  hashMap.put("王宝强", "马蓉");
  hashMap.put("宋喆", "马蓉");
  hashMap.put("刘令博", null);
  hashMap.put(null, "刘亦菲");
  hashMap.put("鹿晗", "关晓彤");

  // 获取到所有的 value
  Collection<Object> values = hashMap.values();

  System.out.println(values); // [孙俪, 马蓉, null, 刘亦菲, 马蓉, 关晓彤]

  for (Object value :values) {
      System.out.println(value); // 获取所有 value
  }
  ```

