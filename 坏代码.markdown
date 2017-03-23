1. 命名、大小写与框架不一致
2. 混用tab、space缩进，缩进格子不统一
3. 同一概念，不同命名
    同一个概念的变量名，在该项目中应该都是统一命名的。这样可以大大减少他人理解
    代码的难度。例如：大家都把玩家对象命名为player。你把它命名为actor，那么另
    人看你的代码就更难理解。
4. 一个函数代码量太大  
    行数太多，需要滚动页面才能看完
    函数太复杂，看着看着就不记得某个变量在哪里声明了，要往回看
5. 一行代码太长  
    通常一行代码不超过80个字符。显示器大可以设置为120。
    最低限度，不要让别人需要拖动编辑器的滚动条才能看完一行代码。
    特殊情况除外，比如lua中一行字符串不好换行。
6. 关键点未进行拆分
```lua
function handle_get_award( player,pkt )

end
```
7. 没有处理异常  
    当程序发现不该出现的异常时，至少能以一种方式告诉程序员程序发生了异常，并且
    尽可能保证数据准确性。方式通常是assert、log...

    直接返回某个值，上一层又未处理。事后又无法追溯异常，这都是不合格的代码
```lua
function handle_buy_item( player,pkt )
    if not pkt.id then
        -- 前端的协议不应该缺少字段，记录一个异常，方便查错
        ELOG( "handle_buy_item no id" )
        return
    end

    local conf = get_buy_conf( pkt.id )
    if not conf then
        ELOG( "handle_buy_item no such conf:%s",tostring(pkt.id) )
        return
    end

    assert( conf.price > 0 ) -- 校验配置正确

    -- ...
end
```