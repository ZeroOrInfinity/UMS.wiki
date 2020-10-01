#### 所属模块:  social 模块
#### 详细配置: `demo 模块 -> `[basic-detail-example](https://github.com/ZeroOrInfinity/UMS/tree/master/demo/basic-detail-example/src/main/resources/application.yml)
```yaml
spring: 
  # 设置缓存为 Redis
  cache:
    type: redis
  # redis
  redis:
    host: 192.168.88.88
    port: 6379
    password:
    database: 0
    # 连接超时的时间
    timeout: 10000
    # redis-lettuce-pool
    lettuce:
      shutdown-timeout: PT500S
      pool:
        max-active: 8
        max-wait: PT10S
        max-idle: 8
        min-idle: 1

ums: 
  # redisCacheManager 设置 
  redis:
    # 是否开启缓存, 默认 false
    open: true
    # 是否使用 spring IOC 容器中的 RedisConnectionFactory， 默认： false
    # 如果使用 spring IOC 容器中的 RedisConnectionFactory，则要注意 cache.database-index 要与 spring.redis.database 一样。
    use-ioc-redis-connection-factory: true
    cache:
      database-index: 1
      default-expire-time: PT200S
      entry-ttl: PT180S
      cache-names:
        - cacheName
```
- 依赖
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<!-- 为了解决 ClassNotFoundException: org.apache.commons.pool2.impl.GenericObjectPoolConfig -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
    <version>2.8.0</version>
</dependency>
```