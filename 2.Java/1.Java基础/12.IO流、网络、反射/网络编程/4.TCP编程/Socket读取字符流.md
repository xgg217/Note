# Socket读取字符流

## 读取字符流

+ 通过 `Socket.getInputStream()` 拿到的是**字节流**（`InputStream`），要按**字符**读取，需要在其上包装一个字符流。核心做法是：`InputStream` → `InputStreamReader` → `BufferedReader`

  ```java
  Socket.getInputStream()          // 字节流 InputStream
          ↓ 包装
  new InputStreamReader(in, charset)   // 字节 → 字符
          ↓ 包装
  new BufferedReader(reader)       // 缓冲 + 按行读取
  ```
  
  ```java
  try (Socket socket = new Socket("example.com", 80)) {
      InputStream in = socket.getInputStream();

      // 字节流 → 字符流，显式指定字符集（推荐 UTF-8）
      BufferedReader reader = new BufferedReader(
          new InputStreamReader(in, StandardCharsets.UTF_8)
      );

      // 按行读取
      String line;
      while ((line = reader.readLine()) != null) {
          System.out.println(line);
      }
  }
  ```

## 写入字符流

+ `Socket.getOutputStream()` 返回的是**字节流**（`OutputStream`），要按**字符**写出，需要在其上包装一个字符流。核心做法是：`OutputStream` → `OutputStreamWriter` → `PrintWriter`（或 `BufferedWriter`）

  ```java
  Socket.getOutputStream()              // 字节流 OutputStream
          ↓ 包装
  new OutputStreamWriter(out, charset)  // 字符 → 字节
          ↓ 包装
  new PrintWriter(writer, autoFlush)    // 提供 println 等方法
  ```

  ```java
  try (Socket socket = new Socket("example.com", 80)) {
      OutputStream out = socket.getOutputStream();

      // 字节流 → 字符流，显式指定字符集
      PrintWriter writer = new PrintWriter(
          new OutputStreamWriter(out, StandardCharsets.UTF_8),
          true  // autoFlush：println 后自动 flush
      );

      writer.println("Hello 世界");
  }
  ```
