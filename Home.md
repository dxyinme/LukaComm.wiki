# 通信协议设计 chatMsg,CynicUServer/Client

## chatMsg 
通信序列化/反序列化使用protobuf协议进行,具体格式如下:
```
from
target
content
MsgType
MsgContentType
```

## CynicUServer/Client
这是经过高并发改造的grpc高性能Server/Client,主要功能是用于进行IM系统最常见的两个操作：SendTo/Pull

[SendTo]() <br>

[Pull]() <br>




