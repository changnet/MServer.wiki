基本bson的rpc编码

1. rpc request

--------------------------
| name | unique_id | ....
--------------------------

0 == unique_id means this call never return

2. rpc response

--------------------------
| unique_id | errno | ....
--------------------------

0 == errno means the call success,otherwise error occur.