继承 cn.tursom.treediagram.modinterface.BaseMod 并且重载 handle 方法。
token 是当前调用该模组的用户 token 对象。
request 是调用页面的对象。
response 是返回页面的对象。

重载 modName 可以自定义模组名，模组名默认为模组类的完整名称。

modPath 是 mod 的私有目录，保证可读可写。

init 和 destroy 是用来管理模组生命周期的方法。 init 在模组加载时会调用，通常来说只会调用一次；destory 在模组生命周期结束时会调用。

BaseMod 还重载了 javax.servlet.http.HttpServletRequest 的 get 操作符，返回请求参数。