# 1.常用复用代码
### 1. 响应`At本机器人`的`群聊`信息(文本)
```
r._GroupAtTextMsgRecieve += (s, e) => 
{ 
    if (Array.BinarySearch(e.AtedQQ.ToArray(), s.CurrentQQ) < 0)
    { 
        /*响应at这个机器人的群聊消息*/ 
    }
};
```
### 2. `取消`服务端本身的订阅转而`自己处理`
```
....
r._GroupAtTextMsgRecieve += null;
r._GroupAtTextMsgRecieve += (s,e) => { /*您的处理函数*/ };
....
```
### 3.当加好友验证信息为123时通过,其他拒绝
```
r.__ON_EVENT_FRIEND_ADD += async (s, e) => {
    _ = e.Content == "123" ? await e.RequestAccept() : await e.RequestDenied();
};
```
