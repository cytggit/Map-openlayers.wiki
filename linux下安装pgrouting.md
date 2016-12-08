#  **linux下安装pgrouting**
## **安装Boost**
* 以后再添加

## **安装m4、GMP、mfpr**

### m4
* 下载&安装：yum install m4

### gmp:
* 下载：[https://gmplib.org/](https://gmplib.org/)
* 编译：./configure && make && make check && make install

### mfpr：
* 下载：[http://www.mpfr.org/](http://www.mpfr.org/)
* 编译：./configure --with-gmp-include=/usr/local/include --with-gmp-lib=/usr/local/lib && make && make check && make install

## **安装cgal** 
* 参考：[CGAL 4.9 - Manual](http://doc.cgal.org/latest/Manual/installation.html)
* 下载：[https://github.com/CGAL/cgal/releases](https://github.com/CGAL/cgal/releases)
* 编译：cmake . && make && sudo make install
* 说明：默认头文件装在 usr/local/include/,  库文件装在 usr/local/lib/.

## **安装pgrouting**
* 下载：[https://github.com/pgRouting/pgrouting/releases](https://github.com/pgRouting/pgrouting/releases)
* 编译：mkdir build && cd build && cmake  .. && make && sudo make install
* 生成的libpgrouting-2.3.so放入/usr/pgsql-9.4/lib/，sql放入/usr/pgsql-9.4/share/extension

