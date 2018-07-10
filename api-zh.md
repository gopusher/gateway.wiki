# 服务接口

服务接口是Comet服务暴露给应用服务的API，便于应用服务对客户端进行下发消息和进行下线处理。

## 消息发送接口

发送消息给指定的一组客户端连接

PHP参考实现：[example](https://github.com/Gopusher/comet/blob/master/service/client/example.php#L43)

Golang参考实现：[example](https://github.com/Gopusher/comet/blob/master/service/client/example.go#L39)

## 下线客户端接口

让指定的一组客户端连接断开

PHP参考实现：[example](https://github.com/Gopusher/comet/blob/master/service/client/example.php#L57)

Golang参考实现：[example](https://github.com/Gopusher/comet/blob/master/service/client/example.go#L46)

