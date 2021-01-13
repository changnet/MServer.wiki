## 环境
* Linux
* GCC ([>= C++17](https://gcc.gnu.org/projects/cxx-status.html))

注意
* 如果需要支持C++11，需要修改几处使用`std::filesystem`的地方
* shell目录中的脚本仅在Debian下测试，不同版本的Debian及其他发行版的Linux可能无法适用，需要根据实际情况手动调整

## 下载
```shell
git clone https://github.com/changnet/MServer.git
cd MServer
git submodule update --init --recursive
```

## 更新submodule
```shell
git submodule foreach git pull origin master
```

## 安装编译环境及系统依赖
* 编译环境 指基础编译工具，如GCC、cmake等工具
* 系统依赖 指一些基础的系统库依赖，如SSL、MySQL等

执行以下脚本可全部安装相关的工具
```shell
cd MServer/shell
./build_env.sh
```

注意：这个工程包含特定版本的第三方库，位于package目录下。执行此脚本可能会覆盖已有版本。如果安装其他版本，不一定兼容

## 设置运行环境
执行以下脚本设置程序的运行环境，比如core文件大小、最大文件句柄数量、core文件格式等待，这个设置不是必须的
```shell
cd MServer/shell
./build_env.sh set_sys_env
```

## 编译主程序
如果上面的依赖均已正确编译，则下面的指令应该会在master/bin目录编译出来一个master二进制文件
```shell
cd MServer/shell
./make.sh
```

## 安装MariaDB
程序运行需要依赖MariaDB，执行以下脚本会安装MariaDB，并且创建一个用于测试的数据库帐号及数据库
```shell
cd MServer/shell
./mariadb.sh install
```

## 安装MongoDB
程序运行需要依赖MongoDB，执行以下脚本会安装MongoDB，并且创建一个用于测试的数据库帐号及数据库
```shell
cd MServer/shell
./mongodb.sh install
```

## 单元测试
```
cd MServer/shell
./start.sh test --filter=string

# --filter参数是可选
```

## 运行
服务器本身并不是一个纯粹的引擎，它本身带了一个例子的（如果你是开启一个新项目，则需要删一些无用的文件）。可以用以下命令来开启测试：
```shell
cd MServer/shell
./start.sh
```

同时还有一个机器人进程用于测试
```shell
cd MServer/shell
./start.sh android
```
