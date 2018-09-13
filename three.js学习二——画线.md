* 定义点

      var point1 = new THREE.Vecotr3(4,8,9); 
      或者
      var point1 = new THREE.Vector3();
      point1.set(4,8,9); 

### 画线

      // 声明一个几何体
      var geometry = new THREE.Geometry(); 
      // 定义线条颜色-由顶点决定
      var color1 = new THREE.Color( 0x444444 ), color2 = new THREE.Color( 0xFF0000 );
      // 定义线条的顶点
      var p1 = new THREE.Vector3( -100, 0, 100 );
      var p2 = new THREE.Vector3(  100, 0, -100 );
      // 生成线条的形状
      geometry.vertices.push(p1);
      geometry.vertices.push(p2);
      geometry.colors.push( color1, color2 );

      // 定义线条的材质
      var material = new THREE.LineBasicMaterial( { vertexColors: true } );

      // 定义线条
      var line = new THREE.Line( geometry, material, THREE.LinePieces );
      // 线条添加进场景
      scene.add(line);

### 实例

![sample](http://localhost:63342/%E5%88%9D%E7%BA%A7%E6%95%99%E7%A8%8Br73/chapter2/2-2.html?_ijt=p1hha2lo5psojmt6e3ebbnq27q)