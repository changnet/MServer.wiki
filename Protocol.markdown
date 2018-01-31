## 协议
这里采用了自动打包、解包的协议处理。方式原本设定为自定义二进制、Flatbuffers、Protobuf，
不过现在只调试了Protobuf。

协议内容分为底层协议头和协议内容。协议内容在Lua脚本中以table表示，为kv结构。

## 底层协议头
底层协议头分为多种，根据打包方式和通信方式不同而不同。如果是TCP，则协议头定义在C++的
header_include.h文件中，可以方便地修改。如果是websocket，则在ws_stream_packet.cpp中
处理。

新项目时，可以前后端约定，以后就不再需要修改了。

## 定义schema文件
通信需要的schema文件(如protobuf的proto文件)写法，需要去看对应官方文档。

前后端通信的协议是工具来管理的，在：https://github.com/changnet/SPEditor

服务端本身各个服务器的通信，则是手动管理的，在：ss_command.lua文件中

## 效率
由于采用了自动打包、解包的方式，会造成大量的Lua table需要gc。对于MMOARPG游戏中大量的
移动、攻击的数据包，这个是会导致gc压力太大。不过这类数据包的特点是结构简单。因此对这几
个特殊的协议采用特殊的打包解包方式，即把数据放在Lua的栈上即可，不创建table。
