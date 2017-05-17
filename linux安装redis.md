### **安装redis**

* 下载：wget http://download.redis.io/releases/redis-3.2.8.tar.gz

* 安装：cd redis-3.2.8 && make

* 启动服务：cd src && ./redis-server redis.conf

* 启动客户端：cd src && ./redis-cli

* 配置redis.conf：参考（http://www.runoob.com/redis/redis-conf.html）

      daemonize yes   → 后台运行
      timeout 300     → 当客户端闲置多长时间后关闭连接，如果指定为0，表示关闭该功能
      logfile "/opt/redis/logs/redis.log" →  日志存放路径
      save 900 1   →  数据同步到数据文件（表示900秒（15分钟）内有1个更改）
      maxclients 100  → 客户端最大连接数
      appendonly yes  → 指定在每次更新操作后进行日志记录
      
      
      
      
* 常用命令：