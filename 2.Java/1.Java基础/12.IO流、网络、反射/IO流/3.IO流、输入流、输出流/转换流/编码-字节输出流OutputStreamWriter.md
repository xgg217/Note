# OutputStreamWriter 字节输出流

## 概述

+ OutputStreamWriter 将 *字符* 输出流转换为 *字节* 输出流(编码)

## 构造方法

+ 构造方法

  ```java
  OutputStreamWriter(OutputStream out)
  OutputStreamWriter(OutputStream out, String charsetName)
  OutputStreamWriter(OutputStream out, Charset charset)
  ```

## 方法

+ 方法

  ```
  方法                      说明
  void write(int c)           写入单个字符
  void write(char[] cbuf)     写入字符数组
  void write(String str)      写入字符串
  void flush()                刷新缓冲区
  void close()                关闭流
  String getEncoding()        获取编码
  ```
