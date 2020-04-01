PolarSecurity是内置的简单防御系统，主要功能是防止滥用和恶意刷屏导致损失大量不必要的资源  
默认开启，配置文件(sec.json):
```json
{
  "initialPriority": 5, //初始权重
  "securityLevel": 1,  //安全等级
  "max_cache": 6, //重复消息检测缓存大小
  "additionDelay": 200, //间隔检测的最大间隔附加延迟
  "Priority": {}
}
```   
# 在检测方式之前
PSec的判定机制是怎么样的?  
它为每条消息设定一个`level`，通过检测们来更改level的大小  
当level超过配置文件中的`securityLevel`时，将会给用户的权重扣1，而当权重低于`busyLevel/忙碌程度`时，关于这个用户的消息将会被拦截。
而PolarSec的检测方式目前有两种（尚不支持自定义分值）:  

# 间隔
当消息间隔小于某个特定的值时，将会为level加1  
计算公式: `BusyLevel + (3 - SecurityLevel) * 128 + AdditionDelay`

# 重复
如果消息里面太多重复(2条，后续支持自定义)就会触发。适用于命令刷屏的情况  
注意:前提是队列长度达到一次max_cache的大小