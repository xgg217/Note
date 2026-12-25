# Socket 类

## 概述

+ java.net.Socket 是 Java 中实现 TCP 客户端通信的核心类，代表两台机器之间通信的一个端点
+ 它封装了底层 Socket 操作，实际工作由 SocketImpl 完成

## 构造方法

+ 构造方法1

  ```java
  // 创建流式 Socket 并连接到指定主机端口
  Socket socket = new Socket("example.com", 80);
  ```

+ Socket() 创建未连接的 Socket，需后续调用 connect()
+ Socket(InetAddress address, int port) 通过 IP 地址连接
+ Socket(String host, int port, InetAddress localAddr, int localPort) 同时绑定本地地址和端口
+ Socket(Proxy proxy) 指定代理类型（如 Proxy.NO_PROXY 忽略代理）

## 方法

### 连接与关闭 方法

+ connect(SocketAddress endpoint)：连接到服务器

+ connect(SocketAddress endpoint, int timeout)：带超时的连接

+ close()：关闭 Socket，释放资源

### 获取流（通信核心） 方法

+ getInputStream()：获取输入流，用于读取数据

+ getOutputStream()：获取输出流，用于发送数据

### 状态查询 方法

+ isConnected()：是否已连接

+ isClosed()：是否已关闭

+ isBound()：是否已绑定本地地址

+ getInetAddress()：获取远程地址

+ getPort()：获取远程端口

