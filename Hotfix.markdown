## 热更原理
此服务器提供了Lua脚本面向对象编程，这一特性依赖于oo.lua和Lua的元表。在创建类时,所有的方
法会存放到元表当中，并交给oo.lua管理。创建对象，数据存储在table本身，而元表则指向一个公
共的元表。热更时，只要更新该元表中的方法即可，而无需改变对象本身的数据。

注：采用元表的方法，会有一定效率的损耗。在使用三重继承时，单纯的函数调用比直接调用函数损
失2/3的性能。

#3 热更入口
- 客户端gm入口(这个还没实现)
- web控制台入口。具体参考http/www/hot_fix.lua这一文件中的例子

## 不可热更的文件
- oo.lua本身
- 各个进程的main.lua入口文件，如gateway/main.lua

## 由oo管理文件的热更
oo.lua这个文件记录了所有对象的元表数据，热更的时候，统一销毁并重新创建即可。参考oo.lua
中的oo.hot_fix函数。

## 需要特殊处理的热更文件
不在oo.lua中管理的文件，需要指定热更的文件名
- xxx_heade
- xxx_cmd
- proto文件夹里的ss_command和proto文件
- global目录下的文件
- module_pre_header.lua
- module_header.lua

不受oo.lua统一管理的文件，是没法预料会在哪里调用，哪里本地化的。因此，这里定义一个规则，
这些文件的入口统一放在module_pre_header.lua和module_header.lua中用requuire_ex引用，
并且不要本地化这些文件里的变量，否则热更不到。

另外，这些文件也没有采用面向对象的写法，里面存放的数据在热更的时候会被清除掉。

规则定义好后，一般情况下，热更module_pre_header和module_header文件即可

## schema文件的热更(pb、bfbs)
schema文件是在C++那边加载的，各个库的处理方式也不一样。在增量热更时，需要指定schema字段
表示是否需要重新加载schema文件，如果是全局热更默认是重新加载的。具体逻辑参考hot_fix.lua

## 热更影响协议转发
在热更时，会自动记录是否注册过协议回调，如果注册了，则会自动广播给其他服务器。

# 批量处理
写个脚本，在svn或git上导出所有变动的文件，转换为以点分割的路径(modules.player.bag.lua，
而不是modules/player/bag.lua)，再传到热更接口即可。

这个脚本目录还没实现