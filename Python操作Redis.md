### Redis是一个高效的key-value型的数据库,它将数据缓存在内存中。现在在Linux上使用redis.有以下一些基本使用方法:
* redis-cli 启动redis客户端
* set key value 设置键值对 跟上ex参数指定其生存时间 如set name downtiser ex 3 这个键值对只在3秒内存在
* keys * 查看现在有哪些key
* get key 获取指定key的value

### python 使用redis要先pip redis模块.