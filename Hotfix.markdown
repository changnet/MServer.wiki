# 热更原理

# 热更入口
- 客户端gm入口
- 控制台入口。http/www.hot_fix.lua

# 不可热更的文件
- oo.lua本身
- 各个进程的main.lua入口文件，如gateway/main.lua

# 由oo管理文件的热更

# 需要特殊处理的热更文件
不在oo.lua中管理的文件，需要指定热更的文件名
- xxx_heade
- xxx_cmd
- proto文件夹里的ss_command和proto文件
- global目录下的文件

新增的文件如果未包含到，则也需要指定文件路径。一般情况下，热更module_header文件即可

# global对象的热更
所有global的对象都放在module_header中，这样，热更该文件时，可以创建新增的global对象。

# schema文件的热更(pb、fbs)

# 热更影响协议转发

# 批量处理
写个脚本，在svn或git上导出所有变动的文件，转换为以点分割的路径(modules.player.bag.lua，
而不是modules/player/bag.lua)，再传给服务器即可。