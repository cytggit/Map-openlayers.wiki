### QGIS：SHAPE TO CSV

* 文字编码转为**UTF-8**

        1. 设置 → 数据源 → 数据源处理；
        2. 忽略shape文件编码声明 的勾去掉；

* SHAPE TO CSV

        1. 选中图层另存为；
        2. 格式：以逗号分隔的值；
        3. 另存为：选择导出的文件；
        4. GEOMETRY：AS_WKT；
        5. WRITE_BOM：YES；
        6. 其他默认，确定；