Welcome to the MServer wiki!

This is my first git wiki.

# MDGS(小型分布式游戏服务器,Mini Distribute Game Server)

ref调用
```c
    lua_pushcfunction( L,traceback );
    lua_getglobal( L,"call_back" );
    LUA_OK != lua_pcall(L,0,0,-2)
```
global调用
```c
    lua_pushcfunction( L,traceback );
    lua_rawgeti(L, LUA_REGISTRYINDEX, ref);
    LUA_OK != lua_pcall(L,0,0,-2)
```
效率对比
```shell
simple benchmark test 10000000 times ref call elapsed time: 2.60 second;global call elapsed time: 2.01 second
simple benchmark test 10000000 times ref call elapsed time: 1.74 second;global call elapsed time: 1.82 second
simple benchmark test 10000000 times ref call elapsed time: 3.28 second;global call elapsed time: 2.74 second
simple benchmark test 10000000 times ref call elapsed time: 1.72 second;global call elapsed time: 1.83 second
simple benchmark test 10000000 times ref call elapsed time: 1.71 second;global call elapsed time: 1.82 second
simple benchmark test 10000000 times ref call elapsed time: 1.71 second;global call elapsed time: 1.83 second
simple benchmark test 10000000 times ref call elapsed time: 1.75 second;global call elapsed time: 1.85 second
simple benchmark test 10000000 times ref call elapsed time: 1.73 second;global call elapsed time: 1.86 second
simple benchmark test 10000000 times ref call elapsed time: 1.74 second;global call elapsed time: 1.87 second
simple benchmark test 10000000 times ref call elapsed time: 1.78 second;global call elapsed time: 1.85 second
simple benchmark test 10000000 times ref call elapsed time: 1.71 second;global call elapsed time: 1.84 second
simple benchmark test 10000000 times ref call elapsed time: 1.71 second;global call elapsed time: 1.85 second
simple benchmark test 10000000 times ref call elapsed time: 1.75 second;global call elapsed time: 1.87 second
simple benchmark test 10000000 times ref call elapsed time: 1.78 second;global call elapsed time: 1.88 second
simple benchmark test 10000000 times ref call elapsed time: 1.73 second;global call elapsed time: 1.86 second
```