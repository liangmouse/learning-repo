# Netty · 定位一个网络框架

课堂日期 2026-12-23（上海时间） · [课堂记录](alma://thread/mxzlmhhq946xd5gfeqp/message/user-1797998077266) · [知识地图](../知识地图.md)

Netty 是 Java 网络应用框架，处理连接、收发字节和协议编解码。Channel 表示连接等 I/O 通道，EventLoop 驱动事件处理，Pipeline 串起多个 Handler。

常见组合是 WebFlux 使用 Reactor Netty 处理 HTTP 网络通信，业务处理器负责返回数据。WebFlux 也能使用其他服务器。

学习顺序可从 TCP、HTTP、阻塞与非阻塞 I/O 开始，再看事件循环和框架选型。

## 课堂表现

这节只问了框架定位和学习顺序。术语用于查阅，未验证能否编写 Handler。

**换个场景**　一次 HTTP 请求中，读取网络字节和判断用户权限分别属于哪一层？
