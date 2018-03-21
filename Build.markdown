## 依赖
* Linux系统
* g++(需要支持C++11)

注：  
* 主事件仅支持epoll，因此仅能在Linux中运行
* 如果不需要FlatBuffers，则支持C++03即可。但目前并没有屏蔽的编译参数，需要手动处理。

## 下载
```shell
git clone https://github.com/changnet/MServer.git
cd MServer
git submodule update --init --recursive
```

注：这个工程包含特定版本的第三方库，位于package目录下，如果你已安装其他版本，不一定兼容

## 编译系统依赖
系统依赖分为两部分，一部分是基础编译工具，如g++、cmake等工具。另一部分是系统共用的库，
如MySQL的库文件、Lua库文件等。

以Debian 7为例，有一自动化脚本"shell/build_env.sh"，其他发行版本请参照这个脚本。

另外，由于各个环境不一样，可能会产生一些意外。比如MongoDB C driver与debian 7.9的
automake版本不兼容，需要手动修改编译文件。在win挂载到linux的目录中，无法解压Linux下的
link文件，都会导致自动化脚本无法运行，需要手动解决。

## 编译子模块依赖
这个服务器依赖不少开源的第三方库，统一以git submodule方式放在master/deps目录下，比如
pbc等。以下命令可直接编译所有子模块。
```shell
cd shell
./make.sh submodule
```

## 编译主程序
如果上面的依赖均已正确编译，则下面的指令应该会在master/bin目录编译出来一个master二进制文件
```shell
cd shell
./make.sh
```

## 运行
服务器本身并不是一个纯粹的引擎，它本身带了一个例子的（如果你是开启一个新项目，则需要删一
些无用的文件）。可以用以下命令来开启测试：
```shell
cd shell
./start.sh all 1 1
```
同时还有一个机器人进程，
```shell
cd shell
./start.sh android 1 1
```

注：有一个egret编写的H5客户端https://github.com/changnet/EgretDemo
