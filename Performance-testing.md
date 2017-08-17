
* Kiss RPC flatbuffer is about 4 times faster than capnp before, and about 5 times faster than analog grpc.Memory resources, CPU resources, network resources occupy less.

 ##### testing environment
* environment：ubuntu 16.04 lts(64位)
* Hardware：xeon cpu e3-1230@3.3GHz x 8
* Memory：8G
* Network:localhost(Local loopback)

![](http://e222f542.wiz03.com/share/resources/c2937bf1-2e53-4f21-902b-65aa23346dd8/index_files/55508328.png)

# GRPC 测试

* 单连接, 同步测试，测试50WQPS：1.5W qps/sec


![57980237.png](http://upload-images.jianshu.io/upload_images/4548881-723c403e749d3641.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* 单连接，异步测试，测试10WQPS：4.4W qps/sec


![61314127.png](http://upload-images.jianshu.io/upload_images/4548881-627c25fde739968a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* 并发测试：1000个客户端，每个客户端测试100QPS， 10万QPS：5W qps/sec


![51612305.png](http://upload-images.jianshu.io/upload_images/4548881-8cc2b9406669a6c0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
#kiss rpc flatbuffer版本测试:
* 单连接 100w QPS同步测试，耗时:20秒，平均每秒5w QPS
* 单连接 100w QPS异步测试,   耗时5秒，平均每秒20w QPS


![54551730.png](http://upload-images.jianshu.io/upload_images/4548881-07baba1a4d9690fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

###### 1000并发异步测试
* 1000并发, 100wQPS异步测试, 耗时:5秒，平均每秒QPS:20W

![54709793.png](http://upload-images.jianshu.io/upload_images/4548881-0cb9d96b8c510ee9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# kiss  rpc capnp版本测试:
* 单连接 50w QPS同步测试，耗时:15秒，平均每秒3.3w QPS
* 单连接 50w QPS异步测试,   耗时9秒，平均每秒5.5w QPS


![54987389.png](http://upload-images.jianshu.io/upload_images/4548881-596fcc7b72ee7a6d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

###### 2.1000并发异步测试:
* 1000并发, 100wQPS异步测试, 耗时:25秒，平均每秒QPS:4W


![55004185.png](http://upload-images.jianshu.io/upload_images/4548881-b0d914b4d5ec43b3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
