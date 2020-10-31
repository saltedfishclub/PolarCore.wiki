SimpleConfig 是一个Gson封装。  
`public SimpleConfig(Plugin plugin, Class<C> configClass)`  
可以存储任意可被gson序列化的对象。   
```java
        // 若在plugin.json内指定了`dataClass`项，polar将会自动初始化这个数据类。
        // 通过以下方法获取(此情况下需要强转):
        getConfig().get();
        // 自己加载一个 SimpleConfig:
        SimpleConfig<OurData> ourSimpleCfg = new SimpleConfig<>(this, OurData.class); //注意:SimpleConfig默认序列化为json
        ourSimpleCfg.saveDefault(); //自动创建默认配置，如果配置文件不存在
        ourSimpleCfg.saveConfig(); //直接**覆盖保存配置**
        ourSimpleCfg.setConfigFileName("data.json"); //设置保存文件名
        ourSimpleCfg.set(new OurData()); //替换掉内部的OurData对象
        getDataFolder(); //获取数据文件夹
```