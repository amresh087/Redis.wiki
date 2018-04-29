1. Download the redis-latest.zip native 64bit Windows port of redis


***

2. Extract redis64-latest.zip in any folder, e.g. in c:\redis
***


3. Run the redis-server.exe using the local configuration

    cd c:\redis

    redis-server.exe redis.windows.conf
***


4. Run redis-cli.exe to connect to your redis instance

    cd c:\redis

    redis-cli.exe
***


5. Start playing with redis :)

    redis 127.0.0.1:6379> SET foo bar
    OK

    redis 127.0.0.1:6379> KEYS *

      1) "foo"
    
    redis 127.0.0.1:6379> GET foo

   "bar"
   redis 127.0.0.1:6379>

***

## Publisher and Subscriber
subscribe "chanelname"

 example

subscribe "amreshchanel"

publish "chanel name" "message"

example

publish "amreshchanel" "hello amresh how are you"



***


* **@Cacheable :** Triggers cache population
* **@CachePut :** Updates the cache, without interfering with the method execution
* **@CacheEvict :** Triggers cache eviction[removing items from cache]
* **@Caching :** Regroups multiple cache operations to be applied on a method
* **@CacheConfig :** Shares some common cache-related settings at class-level
* **@EnableCaching :** Configuration level annotation, enables Caching


## Set cache size and policy for algorithem for which is mostlly used and which is needed delete

redis-server --maxmemory 10mb --maxmemory-policy allkeys-lru

for windows

redis-server.exe --maxmemory 10mb --maxmemory-policy allkeys-lru