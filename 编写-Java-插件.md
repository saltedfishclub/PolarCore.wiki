将 Core 加入你的依赖中，并且编写plugin.json,格式如下：
```json
{
  "name": "PluginName",
  "main": "path/to/the/class",
  "version": "Your_Plugin_Version"
}
```
其中，`main`指向继承了`org.mve.plugin.java.JavaPlugin`的类作为插件主类。  
在主类中重写`onEnable`，`onDisable`分别作为插件的`加载`和`卸载`事件  
```java
import org.mve.plugin.java.JavaPlugin

public class Example extends JavaPlugin{
   @Override
   public void onEnable(){
      Core.getLogger().info("I'm loading!!")
   }

   @Override
   public void onDisable(){
      Core.getLogger().info("I'm un-loading!!")
   }
}
```
  
注意：不要把 Core 也打包进去