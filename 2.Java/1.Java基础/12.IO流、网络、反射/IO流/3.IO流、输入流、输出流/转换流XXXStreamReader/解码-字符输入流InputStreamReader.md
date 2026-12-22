# InputStreamReader 字节输入流

## 概述

+ `InputStreamReader` 将 *字节* 输入流转换为 *字符* 输入流(解码)

+ `InputStreamReader` 是 `Reader` 的子类，可以将 `InputStream` （字节流）包装（转换）成 Reader （字符流）

## 继承关系

+ 继承关系

  ![InputStreamReader继承关系](images/InputStreamReader继承关系.png)

## 构造函数

+ 构造方法

  ```java
  // 使用平台默认编码 不建议使用
  InputStreamReader(InputStream in)
  InputStreamReader(InputStream in, String)

  // 指定编码(常用)
  InputStreamReader(InputStream in, Charset charset)
  InputStreamReader(InputStream in, String charsetName)
  ```

## 方法

+ 方法

  ```
  方法                                    说明
  int read()                                读取单个字符
  int read(char[] cbuf)                     读取字符到数组,返回读取数量
  int read(char[] cbuf, int off, int len)   读取部分字符
  void close()                              关闭流
  String getEncoding()                      获取当前使用的编码
  ```
