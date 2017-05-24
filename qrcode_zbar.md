# zbar安装
## 1、boost安装
	tar zxvf boost_1_53_0.tar.gz
	cd boost_1_53_0/
	./bootstrap.sh
	./b2
## 2、libpng安装
	tar zxvf libpng-1.5.8.tar.gz
	cd libpng-1.5.8/
	./autogen.sh
	./configure
	make && make install
## 3、jpeg安装
	tar zxvf jpegsrc.v9a.tar.gz
	cd jpeg-9a/
	./configure
	make libdir=/usr/lib64
	make libdir=/usr/lib64 install
## 4、ImageMagic安装
	tar zxvf ImageMagick-6.9.3-8.tar.gz
	cd ImageMagick-6.9.3-8
	./configure --enable-share --enable-static LDFLAGS="-L/usr/lib64" CPPFLAGS="-I/usr/include"
	make && make install
	注意:注释掉coders/jpeg.c 348~352行，防止程序中断，在测试程序中使用try{...}catch(Exception e){}吃掉异常，这样可使程序持续运行。以及315-324行，if (image->debug != MagickFalse)到longjmp(error_manager->error_recovery,1);
## 5、libcurl安装
	tar zxvf curl-7.30.0.tar.gz
	cd curl-7.30.0
	./configure
	make && make install
## 6、zbar安装
	tar zxvf zbar-0.10.tar.gz
	cd zbar-0.10
	export PKG_CONFIG_LIBDIR=/usr/local/lib/pkgconfig
	./configure --without-gtk --without-qt
	make && make install
## 7、others
	vim /etc/ld.so.conf 增加 “include /usr/local/lib”
	cp /usr/local/include/ImageMagick-6/* /usr/include/ -rf
	cp /usr/local/lib/libMagic* /usr/lib -f
	cp /usr/lib64/libjpeg* /usr/lib
	cp /usr/local/lib/libzbar* /usr/lib -f
	ldconfig
## 8、测试zbar
	unzip ZBar\ SDK.zip
	cd zbar-master/examples/
	编译如下:
		g++ scan_image.cpp -lzbar -lMagick++-6.Q16 -lMagickCore-6.Q16 -lMagickWand-6.Q16 -o test
		gcc test_scan.c -fPIC -lzbar -lavcodec -lpng15 -lMagick++-6.Q16 -lMagickCore-6.Q16 -lMagickWand-6.Q16 -o ctest
	测试如下:
		./test test14.jpg
