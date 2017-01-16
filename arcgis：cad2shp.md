# CAD TO SHAPE

工具：ARCGIS

### CAD TO 地理数据库

        除polyline
        1、添加数据，选择CAD
        2、数据 → 导出，导出成gdb
        或者
        polyline
        1、ArcToolbox → data interoperability → 快速导入
        2、数据 → 导出，导出成gdb

### 地理数据库 TO SHAPE
  
        1、在地理数据库中，根据属性（layer、entity等）选择并清理无用数据
        2、数据 → 导出，导出成shape

### SHAPE 检查几何（暂时不需要）

        1、将上一步导出的shape加载进arcgis
        2、ArcToolbox → 数据管理工具 → 要素 → 检查几何 → 选择导入数据和导出表 → 确定
        3、shape数据和检查几何导出的表做连接
        4、按属性选择 → 