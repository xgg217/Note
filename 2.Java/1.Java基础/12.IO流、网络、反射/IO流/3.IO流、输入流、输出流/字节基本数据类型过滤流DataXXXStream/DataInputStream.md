# DataInputStream

## 常用方法

+ 常用方法

  ```java
  DataInputStream dis = new DataInputStream(
      new BufferedInputStream(new FileInputStream("data.bin"))
  );

  int i       = dis.readInt();
  double d    = dis.readDouble();
  boolean b   = dis.readBoolean();
  String s    = dis.readUTF();
  char c      = dis.readChar();
  dis.close();
  ```
