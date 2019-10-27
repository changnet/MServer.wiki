代码风格
========

## 文件编码
UTF8 no bom

## 文件名
小写加划线

如果文件定义的是类或者模块，则文件名必须和类名(或模块名一致)

```shell
code_style.cpp
code_style.lua
```
则对应的类为

```cpp
class CodeStyle
{
}
```
```lua
local CodeStyle = oo.class(...)
```

## 缩进
4个空格

## 类名
大驼峰
```cpp
class CodeStyle
{
}
```
```lua
local CodeStyle = oo.class(...)
```

## 函数名
小写加下划线

仅部分特殊的函数允许不一样，例如：
```cpp
class CodeStyle
{
public:
    // 构造函数和析构函数
    CodeStyle();
    ~CodeStyle();

    // 普通函数以小写加下划线命名
    void set_mask(int mask);
};
```
```lua
local CodeStyle = oo.class(...)

-- lua中的构造函数
function CodeStyle:__init()
end
```

## 变量名
成员变量，以下划线开始，小写加下划线

非成员变量，小写加下划线
```cpp
class CodeStyle
{
public:
    // 局部变量及函数参数都是小写加划线
    void set_mask(int mask)
    {
        int old_mask = _style_mask;
        _style_mask = mask;
    }
    int _style_mask; // 成员变量，下划线开头
};
```

## 常量、宏定义
全大写加下划线
```cpp
#define NDBG_MEM
#define MAX_CONNECTION 1024;
const static BUFFER_SIZE = 1024;
```
```lua
local BAG_SIZE = 1024
```

## 枚举

```cpp
// 名字为大驼峰
enum CodeStyleType
{
    // 大写名字首字母加下划线开始，后续以全大写加下划线定义每个枚举值
    CST_NONE      = 0,
    CST_PRETTY    = 1,
    CST_NO_INDENT = 2,

    CST_MAX
}
```

## typedef
与类名一致，大驼峰
```cpp
typedef int CodeStyleMask;
```

## 一些不合理的代码风格
1. 命名、大小写与框架不一致
2. 混用tab、space缩进，缩进格子不统一
3. 同一概念，不同命名
同一个概念的变量名，在该项目中应该都是统一命名的。这样可以大大减少他人理解代码的难度。例
如：大家都把玩家对象命名为player，你把它命名为actor，那么另人看你的代码就更难理解。
4. 一个函数代码量太大  
行数太多，需要滚动页面才能看完  
函数太复杂，看着看着就不记得某个变量在哪里声明了，要往回看
5. 一行代码太长  
通常一行代码不超过80个字符，显示器大可以设置为120。最低限度，不要让别人需要拖动编辑器的
滚动条才能看完一行代码。特殊情况除外，比如lua中一行字符串不好换行。
6. 没有处理异常
当程序发现不该出现的异常时，至少能以一种方式告诉程序员程序发生了异常，并且尽可能保证数据
准确性。方式通常是assert、log...

直接返回某个值，上一层又未处理。事后又无法追溯异常，这都是不合格的代码  
7. 重复的代码太多
如果相同的逻辑在多个地方出现，则应该把逻辑抽象成一个函数去调用。这个具体得看业务需求以及
上线后的风险而定。

## 项目中的规范
仅仅对代码来说，可以不断重构来让其很优雅、高效。但对一个项目来说，则需要考虑历史、时间、
人员变动。旧的项目定义一些规范(甚至是习惯的写法)，非极端情况下还是需要按旧规范来写的。一
些好的规范可以在新项目或者项目重构时引入。

一些常见旧的规范：  
1. Lua模块是否暴露到全局
2. 事件函数用onXXX命名，协议处理函数用handleXXX命名
3. 函数名、变量名的大小写
