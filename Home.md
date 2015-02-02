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