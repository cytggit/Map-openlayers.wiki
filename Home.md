工作中遇到问题的一些记录

### メモ

* 平台：centos7

* 数据库：postgresql+postgis（boost）+pgronting

* 绘图：arcgis（Data Interoperability），qgis

* 式样：udig（sld）

* 发布：geoserver（jdk）

* 前端：html+js+ol3+cesium

### 工具安装

arcgis安装插件data interoperability：[戳这里](https://github.com/cytggit/something/wiki/arcgis%E5%AE%89%E8%A3%85%E6%8F%92%E4%BB%B6data-interoperability)

linux下手动安装GCC：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/linux%E4%B8%8B%E6%89%8B%E5%8A%A8%E5%AE%89%E8%A3%85GCC)

linux下postgresql的主从备份：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/linux%E4%B8%8Bpostgresql%E7%9A%84%E4%B8%BB%E4%BB%8E%E5%A4%87%E4%BB%BD)

linux下安装postgresql postgis：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/linux%E4%B8%8B%E5%AE%89%E8%A3%85postgresql-postgis)

linux下安装pgrouting：[戳这里](https://github.com/cytggit/something/wiki/linux%E4%B8%8B%E5%AE%89%E8%A3%85pgrouting)

安装geoserver：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/geoserver%E5%AE%89%E8%A3%85)

arcgis添加postgresql的连接：[戳这里](https://github.com/cytggit/something/wiki/arcgis%E6%B7%BB%E5%8A%A0postgresql%E7%9A%84%E8%BF%9E%E6%8E%A5)

linux下的工具安装：[戳这里](https://github.com/cytggit/something/wiki/linux%E4%B8%8B%E7%9A%84%E5%B7%A5%E5%85%B7%E5%AE%89%E8%A3%85)

### 处理数据源

arcgis：cad2shp：[戳这里](https://github.com/cytggit/something/wiki/arcgis%EF%BC%9Acad2shp)

qgis：shp2csv：[戳这里](https://github.com/cytggit/something/wiki/qgis%EF%BC%9Ashp2csv)

postgresql存储数据：[戳这里](https://github.com/cytggit/something/wiki/postgresql%E5%AD%98%E5%82%A8%E6%95%B0%E6%8D%AE)

### WEBGIS应用（二维openlayers）

udig编辑geoserver的图层styles：[戳这里](https://github.com/cytggit/something/wiki/udig%E7%BC%96%E8%BE%91geoserver%E7%9A%84%E5%9B%BE%E5%B1%82styles)

基于geoserver的伪三维地图制作：[戳这里](https://github.com/cytggit/something/wiki/%E5%9F%BA%E4%BA%8Egeoserver%E7%9A%84%E4%BC%AA%E4%B8%89%E7%BB%B4%E5%9C%B0%E5%9B%BE%E5%88%B6%E4%BD%9C)

geoserver解决跨域问题：[戳这里](https://github.com/cytggit/something/wiki/geoserver%E8%A7%A3%E5%86%B3%E8%B7%A8%E5%9F%9F%E9%97%AE%E9%A2%98)

geoserver配置ssl：[戳这里](https://github.com/cytggit/something/wiki/geoserver%E9%85%8D%E7%BD%AEssl)

geoserver发布图层：[戳这里](https://github.com/cytggit/something/wiki/geoserver%E5%8F%91%E5%B8%83%E5%9B%BE%E5%B1%82)

路径规划的应用：[戳这里](https://github.com/cytggit/something/wiki/%E8%B7%AF%E5%BE%84%E8%A7%84%E5%88%92%E7%9A%84%E5%BA%94%E7%94%A8)

电子围栏预警：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/%E7%94%B5%E5%AD%90%E5%9B%B4%E6%A0%8F%E9%A2%84%E8%AD%A6)

判断点是否在多边形内部(js)：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/%E5%88%A4%E6%96%AD%E7%82%B9%E6%98%AF%E5%90%A6%E5%9C%A8%E5%A4%9A%E8%BE%B9%E5%BD%A2%E5%86%85%E9%83%A8--%E5%B0%84%E7%BA%BF%E6%B3%95%E5%AE%9E%E7%8E%B0-%EF%BC%88js%EF%BC%89)

### WEBGIS应用（三维Cesium）

Cesium 介绍：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-%E4%BB%8B%E7%BB%8D)

Cesium 学习笔记：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0)

Cesium 核心类Viewer：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-%E6%A0%B8%E5%BF%83%E7%B1%BBViewer)

Cesium Entity API简单例子：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-Entity-API%E7%AE%80%E5%8D%95%E4%BE%8B%E5%AD%90)

Cesium Primitive API简单例子：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-Primitive-API%E7%AE%80%E5%8D%95%E4%BE%8B%E5%AD%90)

Cesium CZML介绍：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-CZML%E4%BB%8B%E7%BB%8D)

Cesium 地图图层和地形介绍：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-%E5%9C%B0%E5%9B%BE%E5%9B%BE%E5%B1%82%E5%92%8C%E5%9C%B0%E5%BD%A2%E4%BB%8B%E7%BB%8D)

Cesium 3D模型：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-3D%E6%A8%A1%E5%9E%8B)

Cesium 镜头（Camera）：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-%E9%95%9C%E5%A4%B4%EF%BC%88Camera%EF%BC%89)

Cesium 坐标变换：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/Cesium-%E5%9D%90%E6%A0%87%E5%8F%98%E6%8D%A2)

### 其他

端口映射：[戳这里](https://github.com/cytggit/GD4Map/issues/1)

linux和windows定期清理tomcat日志：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/linux%E5%92%8Cwindows%E5%AE%9A%E6%97%B6%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F%EF%BC%88%E4%BB%A5tomcat%E5%AE%9A%E6%97%B6%E6%B8%85%E7%90%86%E6%97%A5%E5%BF%97%E5%92%8C%E9%87%8D%E5%90%AF%E4%B8%BA%E4%BE%8B%EF%BC%89)

linux定期监测tomcat状态：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/linux%E5%AE%9A%E6%9C%9F%E7%9B%91%E6%B5%8Btomcat%E7%8A%B6%E6%80%81)

linux 修改主机名 CentOS7：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/linux-%E4%BF%AE%E6%94%B9%E4%B8%BB%E6%9C%BA%E5%90%8D-CentOS7)

centos7 firewalld(防火墙)和systemctl(开机启动服务)相关：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/centos7--firewalld(%E9%98%B2%E7%81%AB%E5%A2%99)%E5%92%8Csystemctl(%E5%BC%80%E6%9C%BA%E5%90%AF%E5%8A%A8%E6%9C%8D%E5%8A%A1)%E7%9B%B8%E5%85%B3)

github上传突破100M限制：[戳这里](https://github.com/cytggit/Map-openlayers/wiki/github%E4%B8%8A%E4%BC%A0%E7%AA%81%E7%A0%B4100M%E9%99%90%E5%88%B6)
