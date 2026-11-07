# 一、仓库说明

这个仓库演示在 Spring Boot 里启动 Netty，并用一套自定义二进制报文通信。里面有服务端和客户端两个模块。代码停在示例阶段。这次归档只阅读源码，没有编译，也没有启动。

父工程 pom 的 description 仍是 “Demonstrate how to use kotlin for development in spring boot.” 仓库里的源码是 Java。

# 二、模块

1. netty-server 是服务端。应用启动后绑定 Netty 端口，入站数据按拆包、白名单、解密、业务分发处理。
- 入口类是 com.ykj.server.Application。
- HTTP 端口是 8080。该模块没有控制器，这个端口上没有业务接口。
- Netty 端口是 9000。

2. netty-client 是客户端。应用启动后连接服务端的 Netty 端口，也可以用 HTTP 再发一条心跳请求。
- 入口类是 com.ykj.client.Application。
- HTTP 端口是 8081。接口是 GET /message/sender，查询参数名是 data。
- 报文类型放在 netty-server。客户端的 pom 依赖整个 netty-server 构件来复用 NettyMessage 和 NettyServiceEnum。

# 三、报文格式

一帧由固定头和变长数据组成。长度字段从第 39 个字节开始，占 4 个字节，数值是后面 data 的字节数。服务端用 LengthFieldBasedFrameDecoder 按这个位置切帧，最大帧长是 Integer.MAX_VALUE。

| 字段 | 长度 | 含义 |
| --- | --- | --- |
| header | 9 字节 | 请求为 NETTY_REQ，响应为 NETTY_RES |
| version | 4 字节 | 整数，当前常量是 1 |
| traceId | 16 字节 | UTF-8 字符串 |
| service | 8 字节 | 长整型业务号 |
| encryptedRequest | 1 字节 | 请求体是否按加密处理 |
| encryptedResponse | 1 字节 | 响应体是否按加密处理 |
| contentLength | 4 字节 | data 的字节数 |
| data | contentLength | 业务数据 |

1. 构造请求或响应时，两个加密标志都写成 true。traceId 由 Hutool 生成 16 位随机字符串。每次构造响应都会新生成 traceId。
- 写出字节时，长度按 data 的实际长度写入。
- setData 会把 contentLength 改成新字节数组的长度。
- 从字节解析时，数据区取当前剩余可读字节，contentLength 单独保存帧里的长度值。

2. 业务号定义在 NettyServiceEnum。
- 1000，符号 HEART_BEAT，说明文字是“用于发送和接收心跳”。
- 1001，符号 UNAUTHORIZED_IP_ACCESS，说明文字是“未授权的 IP 访问”。拒绝访问时，响应体是这段符号的 UTF-8 字节。

# 四、服务端处理

1. NettyServerBootstrapRunner 在 Spring Boot 发出 ApplicationStartedEvent 后启动 Netty。boss 线程组 2 个线程，worker 线程组 16 个线程，线程工厂把它们标成守护线程。
- 绑定地址只带端口，监听所有网卡。启动日志把地址写成 127.0.0.1 加 netty.port。
- 子通道打开 SO_KEEPALIVE。
- 绑定之后，当前线程停在通道的 closeFuture 上，一直等到 Netty 通道关闭。

2. 每条连接的流水线，从头部到尾部依次是日志、拆包解码、白名单、解密、分发、出站加密、出站编码。日志级别是 INFO。

3. 白名单在连接建立时取对端 IP，对照 netty.whitelist。默认值是 127.0.0.1 和 192.168.0.1，按英文逗号切开。
- 地址在名单中时，连接激活事件继续向后传递。
- 地址不在名单中时，记录警告日志，并写出业务号 1001 的响应。通道保持打开。
- 之后的读事件直接向后传递，读路径上不再检查 IP。

4. 入站解密器在 encryptedRequest 为 true 时，用密钥字符串的 UTF-8 字节做 Hutool AES 解密，再把报文交给分发器。示例密钥是 16 个 0，长度是 16 字节。

5. 分发器用 service 查找 InboundMessageService。映射里目前只有心跳，实现类是 HeartBeatMessageService。
- 查不到实现时，调用会遇到空对象。分发器的异常处理会关闭这条连接。
- 心跳处理从当前时刻开始，每 5 秒写出一条业务号 1000 的响应，响应体是不带横线的 UUID。
- 每收到一次心跳请求就多挂一个定时任务。连接断开时没有取消这些任务。
- 方法末尾把原始请求继续向后传递。分发器后面没有再读取入站业务报文的处理器。

6. 出站加密器会加密 data，不读取 encryptedResponse。出站编码器把 NettyMessage 写成字节。
- 白名单拒绝和心跳回复都调用 NettyMessage.toByteBuf()，写出的对象已经是 ByteBuf。
- 这两处写出使用的是各自处理器的上下文，写出起点位于出站加密器和编码器靠近头部的一侧，这两段出站逻辑不会执行。发出去的帧保持明文，帧头里的加密标志仍是 true。

# 五、客户端处理

1. NettyClientBootstrapRunner 也在 ApplicationStartedEvent 里启动。worker 线程组 16 个线程，通道打开 SO_KEEPALIVE，连接地址只传入 netty.port。
- 只传入端口的 InetSocketAddress 表示通配地址 0.0.0.0。
- 连接建立后，当前线程停在 closeFuture 上，一直等到连接关闭。

2. 通道激活时，客户端立刻发送一条心跳请求。数据是不带横线的 UUID。encryptedRequest 为 true 时先做 AES 加密，再写成字节发出。

3. GET /message/sender 把查询参数 data 按 UTF-8 编成心跳请求体，用同一套加密后写出。接口返回空的 200。
- 写出时使用通道初始化阶段保存的第一个处理器上下文。

4. 客户端流水线只有日志，以及一个按 ByteBuf 读取的处理器。收到字节后按报文布局解析，并把结果写进日志。
- 客户端没有长度字段解码器。一次读到的字节若不是完整一帧，字段会按这块缓冲区直接截取。
- 客户端收到响应后不再解密。这和当前服务端心跳回复保持明文是对得上的。

# 六、配置

服务端配置文件是 netty-server/src/main/resources/application.properties。客户端配置文件是 netty-client/src/main/resources/application.properties。

| 配置项 | 服务端 | 客户端 | 作用 |
| --- | --- | --- | --- |
| server.port | 8080 | 8081 | Spring Boot 的 HTTP 端口 |
| netty.port | 9000 | 9000 | 服务端监听端口，客户端连接端口 |
| netty.secret.key | 0000000000000000 | 0000000000000000 | AES 密钥的原文 |
| netty.whitelist | 127.0.0.1,192.168.0.1 | 无此项 | 允许建立连接的 IP |

# 七、源码位置

1. 报文和服务号在 netty-server 的 com.ykj.server.entity。
2. 服务端启动类在 com.ykj.server.netty.NettyServerBootstrapRunner。入站处理器在 inbound 包，出站处理器在 outbound 包。
3. 心跳实现在 com.ykj.server.service.impl.HeartBeatMessageService。
4. 客户端启动类在 com.ykj.client.netty.NettyClientBootstrapRunner。HTTP 入口在 com.ykj.client.controller.MessageSenderController。
5. netty-server/src/test/java/com/ykj/tests/NettyServerTests.java 是空类，里面没有测试方法。
