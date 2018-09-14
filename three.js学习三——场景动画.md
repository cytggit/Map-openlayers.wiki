### 动画方式

* 场景动起来的方法：

1. 让物体在坐标系里面移动，摄像机不动。

2. 让摄像机在坐标系里面移动，物体不动。

* 渲染循环：

不断的执行animate这个函数。也就是不断的执行render()函数。在render()函数中不断的改变物体或者摄像机的位置，并渲染它们，就能够实现动画了。 

       function animate() {
         // 1.1、物体沿x轴左移
         line.position.x-=0.1;  
         // 1.2、整个场景的所有物体左移
         scene.position.x-=1;
         // 2、相机沿x轴右移（物体左移）
         camera.position.x =camera.position.x +1; 
         // 重新绘制渲染结果
         renderer.render( scene, camera ); 
         // 循环执行animate函数
         requestAnimationFrame( animate );
       } 

### 程序性能

