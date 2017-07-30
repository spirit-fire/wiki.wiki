# docker redis

## 1、Dockerfile
	FROM redis

## 2、master && slave
	docker run --net="host" -v /data1/confs/redis/redis-master-6381.conf:/usr/local/etc/redis/redis.conf --name redis-master-6381 -d redis redis-server /usr/local/etc/redis/redis.conf
	docker run --net="host" -v /data1/confs/redis/redis-slave-6381.conf:/usr/local/etc/redis/redis.conf --name redis-slave0-6381 -d redis redis-server /usr/local/etc/redis/redis.conf
	注: 需要修改redis-master-6381.conf, redis-slave-6381.conf(slaveof 120.55.87.8 6381)
