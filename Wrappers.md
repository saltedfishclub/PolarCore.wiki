Wrapper 在信息流中负责处理信息并编译成猫码([CatCode](https://github.com/saltedfishclub/PolarCore/wiki/CatCode))穿递给Core  
编写Wrapper很简单，只需要继承`cc.sfclub.polar.wrapper.Bot`并实现抽象方法。  
建议的做法是重写sendMessage(TextMessage m,String s)，因为好写...可以参考MiraiWrapper  
简单示例([控制台Wtapper](https://github.com/saltedfishclub/PolarCore/blob/master/src/main/java/cc/sfclub/polar/wrapper/SimpleWrapper.java))  
除了实现`Bot`接口外，还应该是一个PolarCore插件以便于载入。详见[编写Java插件](https://github.com/saltedfishclub/PolarCore/wiki/%E7%BC%96%E5%86%99-Java-%E6%8F%92%E4%BB%B6)  
在Wrapper初始化完毕后，使用`Core.getInstance().addBot(Bot实例)`添加你的Wrapper.
示例：[MiraiWrapper](https://github.com/saltedfishclub/MiraiWrapper)