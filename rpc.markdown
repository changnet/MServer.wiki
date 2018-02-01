## rpc
为了简化服务器间的交互，提供了rpc。与协议交互相比，rpc不用编写schema文件，不用定义协议
号。具体的使用方式，参考rpc.lua中以下函数的使用方式：
```lua
function Rpc:declare( method_name,func )
end

function Rpc:invoke( method_name,... )
end

function Rpc:xinvoke( method_name,callback,callback_param,... )
end
```
## 底层编码
底层使用bson来编码，因此是可以保留参数类型的。支持bool、array这些数据类型。所有参数在
底层被存放在一个array中，这一过程是自动处理的。
