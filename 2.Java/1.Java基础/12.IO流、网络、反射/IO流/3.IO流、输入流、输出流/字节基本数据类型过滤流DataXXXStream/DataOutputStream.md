# DataOutputStream

## 常用方法

+ 常用方法

  ```java
  DataOutputStream dos = new DataOutputStream(
      new BufferedOutputStream(new FileOutputStream("data.bin"))
  );

  dos.writeInt(42);          // 写入 4 字节 int
  dos.writeDouble(3.14);     // 写入 8 字节 double
  dos.writeBoolean(true);    // 写入 1 字节 boolean
  dos.writeUTF("Hello");     // 写入 UTF-8 字符串（2 字节长度 + 内容）
  dos.writeChar('A');        // 写入 2 字节 char
  dos.flush();
  dos.close();
  ```
