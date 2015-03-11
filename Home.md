## 资料收集

* https://developers.google.com/protocol-buffers/
* http://zeromq.org/
* http://libevent.org/
* http://www.wangafu.net/~nickm/libevent-book/
* http://www.codedump.info/?cat=24

## 进度与安排

* `2014/11/30` 通过Echo的例子熟悉了Google Protobuf的使用；阅读了`eventrpc`源码，了解了如何使用`libevent`和`protobuf`实现一个C++的RPC模块。

* 接下来先在Linux平台上实现出一个C++ RPC的基础库，方便后续开发。

    - [x] 定义通信协议，需要研究如何将PB序列化成二进制，其中还需要包含有Service下Method的相关信息，然后通过网络传输。
    - [x] 实现RpcChannel，该类的功能是：连接RPC服务器，发送请求，等待请求回复，调用回调函数。
    - [x] 实现RPC的服务器，这个部分需要完成的功能比较多，待细化。
    - [x] Socket封装。在不同的平台下会有不同的实现，同时，Chromium中的消息循环机制代码（`MessageLoopForIO`）在Windows平台和Linux平台接口不一致。

* [ninja源码阅读](https://github.com/zhchbin/p-ninja/wiki/ninja%E6%BA%90%E7%A0%81%E9%98%85%E8%AF%BB%E7%AC%94%E8%AE%B0)

* `2015/02/02` 现阶段回顾
    * RPC模块基本实现完成，可以正常使用
    * 线程模型已定，Master/Slave分别有三个线程来完成交互过程，分别为MAIN，RPC，FILE。主线程用于执行编译过程，是整个程序的核心，RPC线程主要负责通信过程，调用外部接口以及提供服务，FILE线程用于编译后产生出来的文件的传输，目前采取的方式是Slave基于`mongoose`提供http文件服务，Master使用`libcurl`拉取的方式来完成。
    * Slave目前有的功能：可以运行编译命令，并反馈结果。可以接受请求，退出当前程序。

* `2015/02/02 - 2015/02/06` 计划
   - [x] 在Master上实现调度，将编译任务分发到Slave上，并能够获取编译后的Target文件，完成编译。预期时间需要__2 - 3__天。
   - [x] Slave需要定期汇报当前系统的负载，以供调度使用。预期时间：__1__天。

* `2015/02/09 - 2015/02/12` 计划
    - [x] Master：加上Slave调度代码，预期时间：__2小时__
    - [x] Master：下载Slave上编译好的文件部分代码需完善，预期时间：__1__天
    - [x] Windows平台，解决编译错误，加入`libcurl`库等，预期时间：__1__天

* 下阶段的目标
   - [ ] Master上需要对外提供一个HTTP网页监控的功能。目前实现的版本急需优化，用来编译Chromium根本加载不出来。
   - [ ] 优化使用的方式
   - [ ] 测试性能
