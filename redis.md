# redis
## redis 安装
* 很简单呀 tar -zxvf redis-3.2.8.tar
## redis 启动
* sudo /data1/tools/redis-3.2.8/src/redis-server /data1/tools/redis-3.2.8/redis.conf
    * port 6379
    * pidfile /var/run/redis_6379.pid
    * logfile /data1/tools/redis-3.2.8/logs/redis_6379.log
    * databases 16(db0-db15)
    * save ...
    * slaveof <masterip> <masterport> (主从同步)
    * rdb/aof