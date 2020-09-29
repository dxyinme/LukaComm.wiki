## benchmark for [http/udp/grpc]
##### env 
8 cores, 16GB memory , AMD R5 CPU
##### echo func for every protocol
|request count|protocol|time cost|
|:----:|:----:|:----:|
|10000|http|616.33 ms|
|10000|grpc[use old connect]|197.67 ms|
|10000|grpc[reconnect each call]|1654.67 ms|
|10000|udp|298.33 ms|

可以得出结论，在频繁重连的时候，GRPC的效率下降的很快，但是在网络环境稳定的情况下，效率很高。