Perm 是一个抽象类。  
```java
        // 权限
        // 权限使用Perm.of("XX")得到一个权限节点为XX的纯字符串权限。
        // 纯字符串权限指的是，只匹配权限节点是否通过而不进行而次匹配
        // 用户可以通过继承 Perm 并重写 hasPermission(User,Result) 做到自定义权限判断器，第二个参数是权限节点判断结果。
        // 接着这样注册一个权限:
        Perm.register(new MyPerm());
        //注意: Perm.of内部是用的是 WeakHashMap ，这意味着你注册的PermObj若无强引用有可能会被GC
```
MyPerm.class:
```java
public class MyPerm extends Perm {
    @Override
    public Result hasPermission(User user, Result regexResult) {
        if (user.getUserName().equals( "LxnsNB" )) {
            return Result.SUCCEED;
        }
        return Result.FAILED; //Result.BANNED 表示被禁止使用这个权限
    }

    @Override
    public String toString() {
        return "my.perm.node";
    }
}
```