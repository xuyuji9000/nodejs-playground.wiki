- What is RPC?

    > In distributed computing, a remote procedure call (RPC) is when a computer program causes a procedure (subroutine) to execute in a different address space (commonly on another computer on a shared network), which is coded as if it were a normal (local) procedure call, without the programmer explicitly coding the details for the remote interaction.

    [Reference](https://en.wikipedia.org/wiki/Remote_procedure_call)

<br />

- What are the implementations?

    Google: [gRPC](https://grpc.io/) together with [protocol buffer](https://developers.google.com/protocol-buffers/). I wrote this [piece](https://github.com/xuyuji9000/nodejs-playground/tree/master/grpc-playground) for play

    Baidu: [brpc](https://github.com/apache/incubator-brpc)

    Alibaba: [dubbo](https://github.com/apache/dubbo)

    Facebook: [fbthrift](https://github.com/facebook/fbthrift)

<br />

- When to use?

    [REST(JSON) vs RPC(protobuf)](https://stackoverflow.com/questions/52409579/protocol-buffer-vs-json-when-to-choose-one-over-another)
