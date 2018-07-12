# api

The service interface is an API exposed by the Comet service to application service, so that the application service can send messages to the client or kick client connection ( let client offline).

## Send Message To Connections

Send a message to the specified set of client connections.

PHP demo：[example](https://github.com/Gopusher/comet/blob/master/service/client/example.php#L43)

Golang demo：[example](https://github.com/Gopusher/comet/blob/master/service/client/example.go#L39)

## Kick Connections

Disconnect the specified set of client connections.

PHP demo：[example](https://github.com/Gopusher/comet/blob/master/service/client/example.php#L57)

Golang demo：[example](https://github.com/Gopusher/comet/blob/master/service/client/example.go#L46)

