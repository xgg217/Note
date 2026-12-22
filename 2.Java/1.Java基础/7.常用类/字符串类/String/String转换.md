#  String 转换

## String → 基本类型（parseXxx）

+ String → 基本类型（parseXxx）

  ```java
  int i = Integer.parseInt("123");
  double d = Double.parseDouble("3.14");
  long l = Long.parseLong("1000");
  boolean b = Boolean.parseBoolean("true");
  float f = Float.parseFloat("1.5f");
  ```

## String → 包装类（valueOf）

+ String → 包装类（valueOf）

  ```java
  Integer i = Integer.valueOf("123");     // 等价于 Integer.valueOf(Integer.parseInt("123"))
  Double d = Double.valueOf("3.14");
  Boolean b = Boolean.valueOf("true");
  ```

+ 区别：parseInt 返回基本类型 int；
+ valueOf 返回包装类 Integer（内部会走缓存）

## String → char

+ Character 没有 parseChar，因为 String 本身就是字符序列

  ```java
  char c = "A".charAt(0);
  // 或
  char c2 = "A".toCharArray()[0];
  ```

## 基本类型 / 包装类 → String

+ 方式1 字符串拼接（最常用，编译器优化）

  ````java
  int i = 100;
  String s = "" + i;          // "100"
  String s2 = i + "";         // "100"
  ```

+ 方式2 `String.valueOf()`（推荐，null 安全）

  + `String.valueOf(Object)` 对 `null` 返回 `"null"` ，不会抛异常

  ```java
  String s = String.valueOf(100);        // "100"
  String s2 = String.valueOf(3.14);      // "3.14"
  String s3 = String.valueOf(true);      // "true"
  String s4 = String.valueOf('A');       // "A"
  ```

+ 方式3. 包装类的 `toString()`

  ```java
  Integer i = 100;
  String s = i.toString();               // "100"

  String s2 = Integer.toString(100);     // 静态方法，基本类型 → String
  String s3 = Double.toString(3.14);     // "3.14"
  ```

+ 方式4 格式化输出（`String.format` / `formatted` ）

  ```java
  String s = String.format("%d", 100);   // "100"
  String s2 = "值：%d".formatted(100);    // JDK 15+，"值：100"
  ```
