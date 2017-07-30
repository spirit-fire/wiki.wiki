# docker mysql 安装

## 1、Dockerfile
	FROM mysql

## 2、master db
	docker run --name mysql-master-4307 -v /data1/confs/mysql/4307m/4307m.cnf:/etc/mysql/my.cnf -e MYSQL_ROOT_PASSWORD=123456 -p 4307:3306 mysql
	master4307: 
		mysql -h 127.0.0.1 -P 4307 -uroot -p123456
		grant replication slave on *.* to 'slave4307'@'%' identified by 'root';
		show master status;(获取File, Position)

## 3、slave db
	docker run --name mysql-slave0-4307 -v /data1/confs/mysql/4307s/4307s.cnf:/etc/mysql/my.cnf -e MYSQL_ROOT_PASSWORD=123456 -p 14307:3306 mysql
	slave4307:
		mysql -h 127.0.0.1 -P 14307 -uroot -p123456
		change master to master_host='192.168.0.2',master_port=3306,master_user='slave4307',master_password='root',master_log_file='mysql-bin.000004', master_log_pos=434;
		start slave;