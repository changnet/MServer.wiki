# rpc

当一个系统内部需要跨线程、跨进程通信时，如果还用定协议号的方式通信，写代码、看代码那可太累。都需要设计一套完善的rpc模块。

我见过很多种RPC设计，也参考过其他语言的用法。本着简单易用的原则，在设计rpc模块时有以下几点要求

- 不需要schema文件（比如grpc的proto文件）
- 不需要注册函数
- 不需要什么服务注册中心，服务发现之类的东西
- 保持和原函数一致
- 代码工具跳转，辅助提示

理想的情况下，rpc应该是这样的
```lua
-- 线程1中的模块A
function A.foo(a, b, c)
end

-- 线程2中的模块B发起rpc调用
A.foo(1, 2, 3)
```
这很完美，它让rpc调用和本地调用一模一样，完全没有开发上的负担。

但这也很不现实，在复杂的业务需求、性能要求下，它缺少了太多的信息。
- 它要返回数据吗？
- 它没有路由信息，它要往哪里调？
- 在线程2中可能根本不会加载模块A，那这个A.foo从哪来？

为了解决这些问题，开始有各式各样的rpc模块出现。

- `RPC.Call(addr, A.foo, 1, 2, 3)`
曾经在一个多进程单线程的服务器上见过这种设计。这个服务器所有进程加载的文件一样，所以`A.foo`在所有进程上都存在。

这种设计可以直接跳转到`A.foo`，但它的调用形式变了，没了参数提示。而且所有进程加载一样的文件这个也比较粗暴，尤其是拆分的线程节点太多时根本无法接受，所以我没有采用。

- `Rpc.A.foo(addr, p1, p2, p3, ...)`
这是一个类似于python语言rpc的设计，只不过python还需要注册函数，而Lua可以利用元表省去注册函数这一步，但它比`A.foo(1, 2, 3)`多了一个`addr`参数，有点遗憾。

- Java的注解
Java应该是rpc框架最多的语言之一了，它的实现通常是这样：通过`@DubboReference`这个注解来引入一个对象，如果有多个服务提供同一个接口，需要用group等引入不同对象，如`@DubboReference(version = "1.0.0", group = "group1")`
```java
public class Consumer implements CommandLineRunner {
    @DubboReference
    private DemoService demoService;

    @Override
    public void run(String... args) throws Exception {
        String result = demoService.sayHello("world");
        System.out.println("Receive result ======> " + result);
    }
}
```
Lua当然不支持注解，但按Java先创建一个对象再调用的方式翻译为Lua差不多就是
```lua
local A = Rpc.RemoteModule("A", addr)
A.foo(1, 2, 3)
```
嗯，看起来还挺不错的，最终的调用方式一模一样。但如果每次调用我都要先把A模块找出来，那对Lua来说可太麻烦。而且这里的A是局部的，大多数插件识别不了这个类型，并不会跳转到`A.foo`。

- `skynet.call(addr, "lua", "CMD", ...)`
skynet框架我也用了一段时间，但`skynet.call`这种直接传字符串的写法实在太难受，没有任何工具、插件可以跳转，提示。所以基本都会再按自己的想法再包一层。

综合上面的想法，我目前设计的接口是
```lua
Call[addr].A.foo(1, 2, 3) -- 有返回
Send[addr].A.foo(1, 2, 3) -- 无返回

Callback[addr].A.foo(1, 2, 3).Done(cb) -- 异步回调方式

-- 在非模块A所在线程创建A的send代理，然后所有模块都可以直接调用
-- 但它并不能识别call还是send，所以默认只能是send
Rpc.proxy("A", addr)
A.foo(1, 2, 3)

-- 想弄typescript的await方式，但Lua的语法模拟不出来 await A.foo()这样的写法
await.A.foo(1, 2, 3) -- 这样是可以，但这样和Call、Send没啥区别了
```

上面的设计还是不能满足我所有的要求，但目前只能做到这样
- （✓）不需要schema文件（比如grpc的proto文件）
- （✓）不需要注册函数
- （✓）不需要什么服务注册中心，服务发现之类的东西
- （✓）保持和原函数一致（基本算一样吧）
- （✗）代码工具跳转，辅助提示
绝大部分不支持，但我用的插件支持`Send[addr].A.foo`跳转和提示，因为它有`fallback`机制，搜索不到前面的`Send[addr]`就搜索`A.foo`
