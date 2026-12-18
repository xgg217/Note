# FileReader

## 逐字符读取

+ 逐字符读取

  ```java
  try (FileReader reader = new FileReader("test.txt")) {
      int ch;
      while ((ch = reader.read()) != -1) {
          System.out.print((char) ch);
      }
  } catch (IOException e) {
      e.printStackTrace();
  }
  ```

+ 使用缓冲区批量读取

  ```java
  try (FileReader reader = new FileReader("test.txt")) {
      char[] buffer = new char[1024];
      int len;
      while ((len = reader.read(buffer)) != -1) {
          System.out.print(new String(buffer, 0, len));
      }
  } catch (IOException e) {
      e.printStackTrace();
  }
  ```
