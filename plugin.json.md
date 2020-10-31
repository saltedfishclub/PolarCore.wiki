该文件用于引导PolarCore去加载你的插件。  
```json
{
  "name": "ExamplePlugin", //插件名
  "main": "cc.sfclub.example.Main",  //主类
  "version": "0.0.1", //版本号
  "autoRegister": true,  //是否自动注册主类作为事件监听器 「可选」
  "dataClass": "cc.sfclub.example.OurData", //数据类，polarcore将会自动初始化该类作为你插件的SimpleConfig包装目标 「可选」
  "depend": ["aaaa"], //强依赖 「可选」
  "soft-depend": ["aaa"] //软依赖 「可选」
}
```