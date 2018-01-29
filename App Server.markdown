## App Server（应用服务器）
在设计MDGS的时候，是按分布式设计。每个进程处理一些比较独立的逻辑，称为一个App Server。
进程之间保持TCP长连接，通过协议(Protobuf、Flatbuffers...)或Rpc进行交互。这样有助于提高
整个服务器的负载，同时也是游戏中跨服等玩家所必须的。
## 创建一个App Server
启动一个进程时，最原始的指令是这样的：
```shell
master [name] [index] [srvid]
```
master是编译出来的主程序。name即App Server的名字，对应lua_script下的一个目录，index
是设计服务时给该app分配一个唯一的索引即可。srvid是服务器id，这个通常和游戏运营相关，表示
开了多少个服务器了。
```shell
master gateway 1 1
master gateway 2 1
```
上面表示启动了两个gateway进程(index分别设置为1和2)，服务器id都为1。

name必须对应lua_script下的一个目录，并且这个目录必须有一个main.lua作为入口文件。进程
启动时，会把对应的参数传到这个main.lua文件。该目录还有一个setting.lua文件作为该进程的
配置。

具体的例子参考源码中的gateway。

## 逻辑分离
在MDGS中，每一个进程为一个应用服务器。每个应用服务器负责一个比较独立的逻辑。任意两个服务
器之间保持一条TCP连接。应用服务器之间的通信通过该连接以flatbuffers或者RPC进行。相比于
其他分布式系统，如一些Web系统，游戏服务器要求更高的实时性和更复杂的交互性。这使得"比较
独立"这个定义比较难实现，如果逻辑划分不好，则会大量的服务器通信会导致系统性能下降。例如，
在ARPG游戏中，我们可以划分为：

* gateway - 网关，负责网络连接及协议转发
* world   - 世界服，负责玩家数据及基本操作
* zone    - 区域场景服，负现玩家场景处理，一个或多个

假如玩家在zone服务器中战斗并杀死了一个怪，需要给玩家添加经验。而玩家的数据是在world服务
器，那么我们尝试一下RPC：

1. zone服计算出经验后，调用world服的add_exp修改玩家数据
2. zone服直接调用world服的monster_die，由world服计算出经验并修改玩家数据

其实，事情并没有这么简单。因为计算经验并不是这么简单的一件事。在我之前的一个游戏中，它受
以下因素影响：

* 怪物基础经验值:base
* 组队加成:team_factor
* 场景加成:scene_factor
* 世界等级加成:world_factor
* 经验药丹加成:exp\_item_factor
* 玩家与怪物等级差比率:abs((player_lv - monster_lv)*level_factor)

这么复杂的计算，需要world和zone两个服务器中不同的数据混合计算，显示不能用add_exp这么
简单通用的接口(add_exp肯定用于其他经验来源的)，需要在zone中处理怪物死亡时，以base、
monster\_lv等zone中的参数调用world中的add\_monster\_die_exp，无需返回结果。


另外一个典型的例子是聊天。假如实现了一个chat应用服务器，那么玩家聊天就需要检测等级限制、
是否被禁言、扣除道具。那么就需要chat调用world中的on_chat函数，返回结果到chat再广播聊天


最理想的情况当然是一个进程能满足所有逻辑，这样数据交互代价最小。分布式是1 + 1 < 2，
整个系统的性能提高达不到一个服务器的2倍。开发的工作量也会大幅增加。但是，这是值得的，因
为毕竟系统性能突破了1。RPC的出现是尽量让开发的工作量降低一些。使用RPC的同时要合理设计两
个服务器之间的逻辑流程，降低带来的性能损耗。

