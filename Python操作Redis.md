### Redis是一个高效的key-value型的数据库,它将数据缓存在内存中。现在在Linux上使用redis.有以下一些基本使用方法:
* redis-cli 启动redis客户端
* set key value 设置键值对 跟上ex参数指定其生存时间 如set name downtiser ex 3 这个键值对只在3秒内存在
* keys * 查看现在有哪些key
* get key 获取指定key的value

### python 使用redis要先pip redis模块. 为了能在windows上通过pycharm连接redis,需要修改redis的配置文件,将bind 127.0.0.1一行注释掉，再将protectedmode设置为no,在将requirepass一行取消注释，并设置数据库密码，保存后重启redis即可

#### python简单连接数据库:
```python
#Downtiser
import redis
r = redis.Redis(host='192.168.10.30', port=6379,db=0,password='gu996080')  #设置主机ip,端口号和数据库及其密码
r.set('name','noob')
print(r.get('name').decode())
```  
如果需要频繁连接到数据库，可以设置连接池，避免频繁连接:
```python
#Downtiser
import redis
pool = redis.ConnectionPool(host='192.168.10.30', port=6379,db=0,password='gu996080')
r = redis.Redis(connection_pool=pool)
r.set('name','noob')
print(r.get('name').decode())
```

#### redis的几种group: 
* help 操作名 可以查看操作的格式和说明
* **string** 及其操作:
    * set的几个参数:
        1. ex:过期时间,s
        2. px:过期时间,ms
        3. nx: 默认为False,若为Ture，只有指定的key不存在时set的value才会生效
        4. xx: 默认为False,若为Ture, 只有指定的key存在时set才会生效
    * setnx:就是set的nx参数为Ture
    * setex:相当于set加上参数ex SETEX key seconds value
    * psetex: 相当于set加上参数px
    * mset: 批量设置 MSET key value [key value ...]
    * getset: 获取原来key的值并设置新值
    * getrange: 类似于字符串切片 getrange key 开始位置 末位置  **注意** 一个汉字占3个字节
    * setrange: 将指定key的value的指定开始位置起往后的一定字符替换为指定字符, 例如`setrange name 2 noob`(原name是downtiser),再`get name`得到`donoobser`
    * setbit: 将某个key对应的value的二进制形式的指定位的二进制值修改为1或0，例如`name`的值是`D`,对应Ascii吗为68，转换为二进制格式为01000100，所以`setbit name 7 1`即将01000100的末位设为1，对应Ascii码变为69，即E,所以再`get`name的值就变为了E。另外，设置的位不局限与该字符串，可以是任意位数，例如`set name 10000 1`也是可操作的
    * bitcount: 统计一个value的二进制形式中位值为1的位的个数,例如`BITCOUNT n`n的值为D,结果返回2
    * getbit: 获取一个value二进制格式的指定位的值`getbit n 5`(n=D)  返回1
        * ##### 将`setbit`,`bitcount`,`getbit`组合可以使数据库实现一些很高效的功能，例如，当一个网络公司的数据库中存放着几亿用户的数据时，如果想要知道用户在线数和是哪些用户在线，可以设置一个key，每有一个用户登录，就根据用户ID设置这个key的对应位为1，例如，用户6080上线，就将key的6080位设置为1:`setbit key 6080 1`,所以要统计在线人数只要`bitcount key`即可，要知道某个用户是否在线，只要`getbit 用户ID`，若值为1，则证明用户在线,这样若要记录上亿用户的登录信息，只要花费几十MB的空间存储key，效率很高
    * incr：

