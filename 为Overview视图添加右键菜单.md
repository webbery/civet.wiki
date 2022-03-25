Overview右键菜单的事件逻辑如下图：

![图片](https://user-images.githubusercontent.com/5257853/160148504-84e65e85-95f4-45f0-af50-be1c921dddb8.png)

`Civet`在启动时，会根据当前的Overview视图，加载对应的菜单命令。这个菜单命令，在对应插件的`package.json`中注册。  
例如，默认的瀑布流布局视图`grid_view`,注册了两个菜单：  
![图片](https://user-images.githubusercontent.com/5257853/160150261-4910240c-8c6a-4ab3-b25c-360e9de57967.png)

在右键点击事件触发时，由于浏览器的冒泡机制，消息事件从`Parent`节点传递下来。然后进入`Civet`系统默认的右键事件，将弹出菜单。