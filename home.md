Redis Cache
=
Tips：
-
     required: JDK1.5+
Overview
-
#### `RedisCache`是基于`Jedis`的SDK。
+ ①实现了防穿透`缓存`，`分布式锁`，`分布式队列`，本地缓存同步更新<br>
+ ②个性化的redis源配置支持<br>

# Usage:

### RedisCache
`Normal Style`
```Java
	IRedisMap<String, String> cache = Redis.use("redisSourceName");
	cache.put("redisKey","redisValue");
	cache.get("redisKey");
```
`Fluent Style`
```Java
	IRedisMap<String, String> cache = Redis.create().setServiceName("redisSourceName").build();
	cache.put("redisKey","redisValue");
	cache.get("redisKey");
```
### RedisLock
`Normal Style`
```Java
    Lock lock = RedisLock.useSimpleRedisLock("simpleLock", "redisSourceName");
    lock.lock();
    lock.isLocking();
    lock.unlock();
```
`Fluent Style`
```Java
    Lock lock = RedisLock.create().setService("redisSourceName").setLockName("simpleLock").useSimpleRedisLock();
    lock.lock();
    lock.isLocking();
    lock.unlock();
```
### RedisQueue
`Normal Style`
```Java
    Queue<Task> queue = RedisQueue.useSimpleFifoQueue("simpleQueue","redisSourceName");
    queue.enqueue(task1,task2,task3);
    Task task = queue.dequeue();
```
`Fluent Style`
```Java
    Queue<Task> queue = RedisQueue.create().setService("redisSourceName").setQueueName("simpleQueue").useSimpleFifoQueue();
    queue.enqueue(task1,task2,task3);
    Task task = queue.dequeue();
```