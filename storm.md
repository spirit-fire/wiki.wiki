# storm安装

## 0、安装unzip
	yum install unzip 
## 1、zookeeper安装
	tar zxvf zookeeper-3.4.5.tar.gz
	cd zookeeper-3.4.5
	vim conf/zoo.cfg
	dataDir=/data1/ln/zookeeper
	server.1=10.72.63.11:4887:5887
## 2、zeromq安装
	tar axvf zeromq-4.0.4.tar.gz
	cd zeromq-4.0.4
	./configure
	make
	make install
	ldconfig
## 3、jzmq安装
	unzip jzmq-master.zip
	cd jzmq-master
	./autogen.sh
	./configure
	make
	make install
## 4、安装storm
	wget https://github.com/downloads/nathanmarz/storm/storm-0.8.1.zip  
	unzip storm-0.8.1.zip  
	修改storm.yaml配置文件Storm发行版本解压目录下有一个conf/storm.yaml文件，用于配置Storm。
		注意: 配置中的":"两侧必须有空格！！！
		      配置选项之间的间隔不能用tab键来分割！！！
		      分配多少个端口就表示启动多少个进程
		      UI查看: 10.73.63.11:18080
		 storm.zookeeper.servers : 
			 - "10.73.63.11"
		 nimbus.host : "10.73.63.11"
		 ui.port : "18080"
		 storm.local.dir : "/data1/ln/storm_data"
		 supervisor.slots.ports :
			 - 6700
			 - 6701
			 - 6702
			 - 6703
## 5、storm运行示例：
	打包时maven配置:
		<dependency>
			<groupId>storm</groupId>
			<artifactId>storm</artifactId>
			<version>0.9.0.1</version>
			<scope>provided</scope>
		</dependency>
	/data1/thd/storm-0.8.1/bin/storm ui &
	/data1/thd/storm-0.8.1/bin/storm nimbus &
	/data1/thd/storm-0.8.1/bin/storm supervisor &
	启动jar包 /data1/thd/storm-0.8.1/bin/storm jar ./storm-0.0.1-SNAPSHOT.jar com.weibo.datamining.storm.StormEntry ./out.txt
	停止jar包 /data1/thd/storm-0.8.1/bin/storm kill 'Test storm!'