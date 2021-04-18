

# env 

8 cores, 16GB memory , AMD R5 CPU 

[测试程序目录](https://github.com/dxyinme/LukaComm/tree/master/main)

# benchmark in multi-protocol
#### echo func for every protocol
|request count|protocol|time cost|
|:----:|:----:|:----:|
|10000|http|616.33 ms|
|10000|grpc[use old connect]|197.67 ms|
|10000|grpc[reconnect each call]|1654.67 ms|
|10000|udp|298.33 ms|
|10000|kcp [reconnect each call] datashards=0, parityshards=0|1766 ms|
|10000|kcp [use old connect] datashards=0, parityshards=0|1231 ms|
|10000|kcp [use old connect] datashards=10, parityshards=1|1255 ms|

可以得出结论，在频繁重连的时候，GRPC的效率下降的很快，但是在网络环境稳定的情况下，效率很高。原本的设想是使用udp作为底层传输协议的，但是在多次实验中，udp协议经常出现返回值是nil或者连接阻塞的情况，所以放弃了udp改使用grpc作为底层通信协议, kcp由于在各种参数下的表现情况都不如意,则不考虑使用

# benchmark for [udp/grpc/mutli-protocol]

### 1.large data in single client

#### (1) each message sending-gap = 0 ms
----

**1000 messages, 200 ms delay**

|protocol|timeout rate in client|timeout rate in server|time cost|
|:----:|:----:|:----:|:----:|
|udp|67.2%|0%|55.62 ms|
|grpc|0%|0%|43.22 ms|
|multi-protocol|0%|0%|43.750 ms|


**10000 messages, 200 ms delay**

|protocol|timeout rate in client|timeout rate in server|time cost|
|:----:|:----:|:----:|:----:|
|udp|80.20%|7.72%|582.29 ms|
|grpc|92.56%|80.01%|389.28 ms|
|multi-protocol|0%|0.01%|507.19 ms|

**10000 messages, 3000 ms delay**

|protocol|timeout rate in client|timeout rate in server|time cost|
|:----:|:----:|:----:|:----:|
|udp|79.70%|6.12%|591.33 ms|
|grpc|0%|0%|379.28 ms|
|multi-protocol|0%|0%|501.19 ms|

#### (2) each message sending-gap = 10 ms
----
**1000 messages, 200 ms delay**

|protocol|timeout rate in client|timeout rate in server|time cost|
|:----:|:----:|:----:|:----:|
|udp|0%|0%|10071.72 ms|
|grpc|0%|0%|10080.83 ms|
|multi-protocol|0%|0%|10078.40 ms|

**10000 messages, 200 ms delay**

|protocol|timeout rate in client|timeout rate in server|time cost|
|:----:|:----:|:----:|:----:|
|udp|0%|0%|1 min 40.706 s|
|grpc|0%|0%| 1 min 40.791 s|
|multi-protocol|0%|0%|1 min 40.712 s|


#### (3) each message sending-gap = 5 ms
----
**1000 messages, 200 ms delay**

|protocol|timeout rate in client|timeout rate in server|time cost|
|:----:|:----:|:----:|:----:|
|udp|0%|0%|5080.89 ms|
|grpc|0%|0%|5075.73 ms|
|multi-protocol|0%|0%|5078.49 ms|


**10000 messages, 200 ms delay**

|protocol|timeout rate in client|timeout rate in server|time cost|
|:----:|:----:|:----:|:----:|
|udp|0%|0%|50.7074 s|
|grpc|0%|0%| 50.7376 s |
|multi-protocol|0%|0%|50.7713 s |

由于grpc对于延时要求比较高,所以在小段,有间隔的消息传输的时候我们可以使用udp,在大量消息传输的时候我们再更改时延,使用grpc

update：当使用新的组合信息传输方式multi-protocol的时候，无论是在何种情况下，丢包都几乎可以避免。


### 2.large connections in many clients

[测试脚本](https://github.com/dxyinme/LukaComm/tree/master/test_script/CynicU-test)


**100 clients**

|protocol|timeout|RAM usage(vmRSS)|client setup time|
|:----:|:----:|:----:|:----:|
|udp|0| 8896 KB | 0.1 s|
|grpc|0| 17872 KB| 0.1 s|


**1000 clients**

|protocol|timeout|RAM usage(vmRSS)|client setup time|
|:----:|:----:|:----:|:----:|
|udp|0|11500 KB|0.1 s|
|grpc|0|99858 KB|0.1 s|

**max alive clients**

|protocol|timeout|client setup time|max alive clients|
|:----:|:----:|:----:|:----:|
|udp|0|0.1 s|1656|
|grpc|0|0.1 s|1017|

grpc的达到上限的原因是连接超时,可以见得对于来说,这已经达到了grpc client的连接上限.

udp达到上限的原因是系统内核资源不能够创建更多的test client,所以当前的数据暂时不是他的连接上限, 正在研究更好的方案来进行上限测试.


## prepare test-work for change md5 to murmur3hash
```
goos: linux
goarch: amd64
pkg: github.com/dxyinme/LukaComm/CynicU/SendMsg
Benchmark_Murmur3hash64_256
Benchmark_Murmur3hash64_256-8       	1000000000	         0.000009 ns/op
Benchmark_Murmur3hash64_512
Benchmark_Murmur3hash64_512-8       	1000000000	         0.000015 ns/op
Benchmark_Murmur3hash64_1024
Benchmark_Murmur3hash64_1024-8      	1000000000	         0.000022 ns/op
Benchmark_Murmur3hash64_1048576
Benchmark_Murmur3hash64_1048576-8   	1000000000	         0.0201 ns/op
Benchmark_MD5Hash_256
Benchmark_MD5Hash_256-8             	1000000000	         0.000013 ns/op
Benchmark_MD5Hash_512
Benchmark_MD5Hash_512-8             	1000000000	         0.000013 ns/op
Benchmark_MD5Hash_1024
Benchmark_MD5Hash_1024-8            	1000000000	         0.000024 ns/op
Benchmark_MD5Hash_1048576
Benchmark_MD5Hash_1048576-8         	1000000000	         0.0221 ns/op
```