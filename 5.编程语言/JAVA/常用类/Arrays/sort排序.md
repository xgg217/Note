# Arrays.sort

## Arrays.sort(arr) 排序（升序）

+ 排序（升序）

  ```java
  import java.util.Arrays;

  int[] arr = {3, 1, 4, 1, 5, 9, 2, 6};
  Arrays.sort(arr); // [1, 1, 2, 3, 4, 5, 6, 9]
  ```

  ```java
  String[] strs = {"banana", "apple", "cherry"};
  Arrays.sort(strs);              // 按字典序
  ```

+ 部分排序 `[from, to)`

  ```java
  import java.util.Arrays;

  int[] arr = {3, 1, 4, 1, 5, 9, 2, 6};
  Arrays.sort(arr, 0, 3);
  ```

## 降序

+ 降序（基本类型不能用 Comparator！必须用包装类）

  ```java
  // 降序（基本类型不能用 Comparator！必须用包装类）
  Integer[] boxed = {5, 2, 8, 1};
  Arrays.sort(boxed, Collections.reverseOrder());  // [8, 5, 2, 1]

  // 自定义比较器
  Arrays.sort(strs, (a, b) -> b.compareTo(a));     // 降序
  ```

+ int[] 等基本类型数组不能直接传 Comparator，因为泛型不支持基本类型。降序需先转 Integer[]，或排序后手动反转

## 二维数组排序

+ 二维数组排序

  ```java
  int[][] matrix = {{3, 1}, {1, 2}, {2, 5}};
  Arrays.sort(matrix, (x, y) -> x[0] - y[0]);  // 按每行第一个元素升序
  ```

+ 算法：基本类型用双轴快排（Dual-Pivot Quicksort），对象用 TimSort（稳定）。复杂度 O(n log n)
