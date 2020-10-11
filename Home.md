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
这里使用了一种并发机制来降低SendTo操作的耗时，具体操作如下 <br>
```go
func (s *Server) SendTo(ctx context.Context, in *chatMsg.Msg) (*chatMsg.Ack, error) {
	defer func(){
		go s.w.SendTo(in)
	}()
	pbIn, err := proto.Marshal(in)
	if err != nil {
		return nil, err
	}
	return &chatMsg.Ack{Md5: MD5.CalcMD5(pbIn)},nil
}
```
通过defer语句可以把操作延迟到sendTo函数结束之后再进行。这样，SendTo函数只需要返回一个Ack，表示收到消息了即可。
[Pull]() <br>

## CynicUServer/Client
这段时间做了一下压力测试 [benchmark](https://github.com/dxyinme/LukaComm/wiki/benchmark#benchmark-for-httpudpgrpc)，萌生了对Send操作进行改动的想法。<br>


