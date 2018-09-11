* 定义点

      var point1 = new THREE.Vecotr3(4,8,9); 
      或者
      var point1 = new THREE.Vector3();
      point1.set(4,8,9); 

### 画一条彩线

      // 声明一个几何体
      var geometry = new THREE.Geometry();
      // 定义一种线条的材质
      var material = new THREE.LineBasicMaterial( { vertexColors: true } );
      
      
      
      
      


                
                var color1 = new THREE.Color( 0x444444 ), color2 = new THREE.Color( 0xFF0000 );

                // 线的材质可以由2点的颜色决定
                var p1 = new THREE.Vector3( -100, 0, 100 );
                var p2 = new THREE.Vector3(  100, 0, -100 );
                geometry.vertices.push(p1);
                geometry.vertices.push(p2);
                geometry.colors.push( color1, color2 );

                var line = new THREE.Line( geometry, material, THREE.LinePieces );
                scene.add(line);