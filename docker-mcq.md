# docker mcq 安装

## 1、Dockerfile
```
ROM centos
MAINTAINER geekbook

# mkdir in container
RUN mkdir -p /data0/tools
RUN mkdir -p /data0/data/mcq/log

# ADD start_mcq.sh
ADD start_mcq.sh /

# ADD tar.gz to container
COPY db-5.0.21.tar.gz /data0/tools
COPY memcacheq-0.2.0.tar.gz /data0/tools

# yum install libevent libevent-devel gcc make
RUN yum install -y libevent libevent-devel gcc make

# tar berkeleydb && memcacheq
WORKDIR /data0/tools
RUN tar -zxvf db-5.0.21.tar.gz
RUN tar -zxvf memcacheq-0.2.0.tar.gz

# berkeleydb make && make install
WORKDIR /data0/tools/db-5.0.21/build_unix
RUN ../dist/configure --prefix=/data0/tools/berkeleydb
RUN make
RUN make install
RUN echo "/data0/tools/berkeleydb/lib/" >> /etc/ld.so.conf
RUN ldconfig

# memcacheq make && make install
WORKDIR /data0/tools/memcacheq-0.2.0
RUN ./configure --with-libevent=/usr/lib64 --with-bdb=/data0/tools/berkeleydb --enable-threads
RUN make
RUN make install

CMD /bin/bash /start_mcq.sh
```


## 2、start_mcq.sh
```
#!/bin/bash
memcacheq -d -uroot -r -p11212 -H /data0/data/mcq -N -R -v -L 1024 -B 1024 >> /data0/data/mcq/log/error.log 2>&1 &
```

## 3、start mcq
docker run -it --name geekbook_mcq11213 -p 11213:11212 -d geekbook_mcq0 /bin/bash