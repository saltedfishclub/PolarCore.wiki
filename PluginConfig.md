PluginConfig封装了Gson和文件读取的步骤  
MyConfig.java:
```java
public class MyConfig extends PluginConfig {
    public String Str = "预设值";
    public Config(JavaPlugin p) {
        super(p);
    }
}
```
   
保存：  
```java
        File f = new File(this.getDataFolder().getAbsolutePath() + "/config.json");
        MyConfig config = new MyConfig(this);  //this是插件实例
        if (!f.exists()) {
            config.saveConfig();
        }
```
  
读取：  
```java
conf = (MyConfig) new MyConfig(this).reloadConfig();
System.out.println(conf.Str) //输出"预设值"
```
实际上MyConf就是个`GSON POJO`...  
# 奇技淫巧
 * 重写 `String getConfigName()`可以做到使用其他文件名