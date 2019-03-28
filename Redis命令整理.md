


1. 远程登录
$ redis-cli -h host -p port -a password
eg:
redis-cli -h 10.177.96.176 -p 6333 -a hzxxx

2. 键命令（key）：用于管理 redis 的键
基本语法
-   COMMAND KEY_NAME
-   del key
-   dump key: 序列化给定 key ，并返回被序列化的值。
-   EXISTS key 
-   EXPIRE key seconds
-   KEYS pattern (模式匹配 *)
-   MOVE key db 将当前数据库的 key 移动到给定的数据库 db 当中。
-   TTL key 以秒（PTTL毫秒）为单位，返回给定 key 的剩余生存时间
-   TYPE key 返回 key 所储存的值的类型。

3. 数据结构
redis 键值存储，key-value,key是String类型，value可以为各种数据结构
- String :
    - set get 
    - mget(获取多个给定key的值)
    - MSET key value [key value ...]同时设置一个或多个 key-value 对
    - getset key value将给定 key 的值设为 value ，并返回 key 的旧值(old value)
    - APPEND key value
    - INCR key  ; DECR key

- hash
    - HSET key field value 
    - HMSET key field1 value1 [field2 value2 ]
    - HGET key field 
    - HMGET key field1 [field2] 
    - HDEL key field1 [field2] 
    - HEXISTS key field 
    - HKEYS key 
    - HLEN key 

- list 字符串列表
    - LSET key index value 通过索引设置列表元素的值
    - LPUSH key value1 [value2] 在列表头部添加一个或多个值
    - RPUSH key value1 [value2] 
在列表尾部添加一个或多个值
    - LPUSHX key value 将一个值插入到已存在的列表头部
    - LPOP key 移出并获取列表的第一个元素
    - RPOP key 移除列表的最后一个元素
    - BLPOP key1 [key2 ] timeout 
（blocking list pop）移出并获取列表的第一个元素， 如果列表没有元素会阻塞列表直到等待超时或发现可弹出元素为止
    - BRPOP key1 [key2 ] timeout 
移出并获取列表的最后一个元素， 如果列表没有元素会阻塞列表直到等待超时或发现可弹出元素为止

- set 无序集合
    -  SADD key member1 [member2] 
向集合添加一个或多个成员
    - SREM key member1 [member2] 
移除集合中一个或多个成员
    - SPOP key 
移除并返回集合中的一个随机元素
    - SCARD key 获取集合的成员数
    - SDIFF key1 [key2] 返回给定所有集合的差集
    - SINTER key1 [key2]返回给定所有集合的交集
    - SUNION key1 [key2]返回所有给定集合的并集
    - SISMEMBER key member 判断member元素是否是集合key的成员
    - SMEMBERS key 返回集合中的所有成员

- sorted set 每个元素都会关联一个double类型的分数。redis正是通过分数来为集合中的成员进行从小到大的排序。
有序集合的成员是唯一的,但分数(score)却可以重复。
    - ZADD key score1 member1 [score2 member2] 向有序集合添加一个或多个成员，或者更新已存在成员的分数
    - ZREM key member [member ...] 移除有序集合中的一个或多个成员
    - ZCARD key 获取有序集合的成员数
    - ZSCORE key member 返回有序集中成员的分数值

4. pub/sub
- PUBLISH channel message 将信息发送到指定的频道
- SUBSCRIBE channel [channel ...] 
订阅给定的一个或多个频道的信息
- UNSUBSCRIBE [channel [channel ...]] 
指退订给定的频道

5. redis连接
- PING 查看服务是否运行
- QUIT 关闭当前连接
- SELECT index 切换到指定的数据库
- ECHO message 打印字符串
- AUTH password 验证密码是否正确

