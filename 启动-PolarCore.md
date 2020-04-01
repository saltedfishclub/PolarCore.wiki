环境需求：
 - Java8 or higher
 - MySQL
 - Linux

注：Windows暂未测试，可能会有部分编码问题  
`java -jar ./Core-XX.jar`  
直接启动PolarCore,将会生成配置文件并退出服务器。修改配置文件后重启即可。
配置文件:  
```json
{
  "config_version": 6, //配置文件版本 勿更改
  "version": "dev", //实例版本标识
  "name": "Polar", //实例名称
  "debug": false,  //输出调试日志
  "startsWith": "/p",  //命令前缀
  "usePolarSecurity": true,  //使用PolarSecurity
  "database": {
    "host": "数据库FQDN:端口",
    "user": "用户",
    "password": "密码",
    "database": "数据库名"
  },
  "groups": [  //预设权限组
    {
      "nodes": [ //权限组节点列表
        ".*"
      ],
      "pGroup": "OPERATOR", //权限组名称
      "isDefault": false  //是否为默认组(下面的优先级比上面的要高)
    },
    {
      "nodes": [
        "member.mod.*",
        "member.basic.*"
      ],
      "pGroup": "MODERATOR",
      "extend": "MEMBER", //继承哪个组的节点列表?
      "isDefault": false
    },
    {
      "nodes": [
        "member.basic.*"
      ],
      "pGroup": "MEMBER",
      "isDefault": true
    }
  ]
}
```
注意：PolarCore 并不携带任何基础命令（除了内置模块和fallback）  
如果需要基础的命令模块请前往[PolarBase](https://github.com/saltedfishclub/PolarBase)