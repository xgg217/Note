# 基础

## 概述

+ ServerSocket 是 Java 网络编程中用于服务端的类，位于 java.net 包中
+ 它负责监听来自客户端的连接请求，并返回一个 Socket 对象用于与客户端通信

## 与 Socket 的关系

+ ServerSocket 与 Socket 是配合使用的服务端/客户端关系：

  + ServerSocket：服务端监听器，绑定端口，调用 accept() 等待连接

  + Socket：客户端主动连接服务端；同时，accept() 返回的也是 Socket，代表服务端与某个客户端的专用通信通道

+ 一个 ServerSocket 可以接受任意数量的客户端连接（受操作系统限制），每个连接对应一个独立的 Socket，它们共享同一个服务端监听端口，但通过不同的客户端地址/端口组合来区分



## 构造方法

+ ServerSocket() 创建未绑定的 ServerSocket
+ ServerSocket(int port) 绑定到指定端口，默认 backlog=50
+ ServerSocket(int port, int backlog) 指定端口和等待队列长度

  ```java
  // 绑定到本机所有网卡的 8080 端口，等待队列 100
  ServerSocket ss = new ServerSocket(8080, 100);
  ```

+ ServerSocket(int port, int backlog, InetAddress bindAddr) 绑定到指定 IP 和端口

  ```java
  // 只绑定到特定网卡 IP
  ServerSocket ss2 = new ServerSocket(8080, 50, 
      InetAddress.getByName("192.168.1.100"));
  ```

## 方法

+ accept() 阻塞等待客户端连接，返回 Socket
+ close() 关闭 ServerSocket
+ isClosed() 是否已关闭
+ isBound() 是否已绑定端口
+ getLocalPort() 获取监听的本地端口
+ setSoTimeout(int ms) 设置 accept() 超时时间（0 为无限）
+ setReuseAddress(boolean) 是否允许端口复用（重启时有用）
+ setReceiveBufferSize(int) 设置接收缓冲区大小
+ getInetAddress() 获取绑定的地址

## 示例

+ 基本使用示例

  ```java
  try (ServerSocket server = new ServerSocket(8080)) {
      server.setSoTimeout(10000); // accept 最多阻塞 10 秒
    
      while (true) {
          try {
              // 阻塞等待客户端连接
              Socket client = server.accept();
            
              // 通常将 client 交给线程池或新线程处理
              handleClient(client);
          } catch (SocketTimeoutException e) {
              // 超时后继续循环，ServerSocket 仍可用
          }
      }
  } catch (IOException e) {
      // 处理绑定或 IO 异常
  }
  ```
