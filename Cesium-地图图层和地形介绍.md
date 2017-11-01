### 地图图层介绍

cesiumjs中可定制多种图层，可以使用www上很多地图提供商的图层数据，也可以使用自己的地图数据。cesiumjs的地图图层本质上是一些瓦片数据。

对于地图瓦片数据，OGC(Open Geospatial Consortium开放地理联盟)有很多标准，如TMS、WMTS、各个商业公司也有自己的内部标准。

如果需要自己提供地图图层数据，就需要自己实现一个imageryProvider并赋予viewer的imageryProvider属性。

现在不用到，例子：[别人的WMS](http://blog.csdn.net/happyduoduo1/article/details/51942830)

### 地形介绍

现在不用到，例子：[别人的介绍](http://blog.csdn.net/happyduoduo1/article/details/51942849)