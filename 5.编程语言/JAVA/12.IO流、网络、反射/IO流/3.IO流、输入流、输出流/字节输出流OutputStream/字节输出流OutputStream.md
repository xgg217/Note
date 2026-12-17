# OutputStream

+ OutputStream 是 Java I/O 体系中所有字节输出流的抽象基类（位于 java.io 包）
+ 它定义了将字节数据写入目标（文件、网络、内存等）的基本契约，本身是抽象类，不能直接实例化，需要通过子类使用

## 子类

+ FileOutputStream 写入文件

  ![alt text](文件输出流FileOutputStream/FileOutputStream继承关系.png)

+ ByteArrayOutputStream：写入内存字节数组

+ BufferedOutputStream：带缓冲的输出流，减少系统调用

+ ObjectOutputStream：序列化对象

+ PipedOutputStream：线程间管道通信

+ FilterOutputStream：装饰器基类，用于包装其他流
