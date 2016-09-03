# 通讯协议详述

## 总述
- 棋局含有1个服务器和2个客户端
- 每个客户端代表1个团队，每个团队含有2个玩家
- 客户端与服务器之间，通过 TCP SOCKET 通讯
- 消息均为为文本模式，使用 ASCII 字符表示

## 词语解释

|词语|解释|
|:-:|:-:|
|chessman|棋子|
|squareness|组成棋子的小方块|
|chessboard|棋盘|
|pane|组成棋盘的小方格|

## 棋局流程及消息

## 消息格式

消息内容均为文本字符，缺省都是小写字母。格式为：消息体长度+消息体。如下所示：
```
00165{
        "msg_name" : "registration",
        "msg_data" : {
            "team_id" : 10011,
            "team_name" : "test"
        }
    }
```
其中开头数字为消息体长度，之后内容为消息体。  
**消息体长度**：指示消息体的长度（不包括长度自身），固定为5个字符，不足5位高位补填0。  
**消息体**：Json 格式。

## 注册消息
```
{
    "msg_name" : "registration",
    "msg_data" : {
        "team_id" : 10011,
        "team_name" : "test"
    }
}
```
**含义**：客户端向服务器注册自己的队ID和队名  
**说明**：  
* team_id：本队ID，程序运行时的输入参数，请参见《开发调试资源》。
* team_name：本队名，程序签名，硬编码在程序中，最大长度为10，不支持中文和特殊字符。

## 游戏开始消息
```
{
    "msg_name" : "game_start",
    "msg_data" : {
        "players": [
            {"team_id" : 10011, "player_id" : 1, "birthplace" : {"x" : 0,  "y" : 0}},
            {"team_id" : 10088, "player_id" : 2, "birthplace" : {"x" : 0,  "y" : 19}},
            {"team_id" : 10011, "player_id" : 3, "birthplace" : {"x" : 19, "y" : 19}},
            {"team_id" : 10088, "player_id" : 4, "birthplace" : {"x" : 19, "y" : 0}}
        ]
    }
}
```
**含义**：服务器通知客户端游戏开始，并告知游戏的初始参数  
**说明**：  
* team_id：团队ID
* player_id：玩家ID
* birthplace：玩家出生地坐标

## 询问消息
```
{
    "msg_name" : "inquire",
    "msg_data" : {
        "hand_no" : 1,
        "team_id" : 10011,
        "player_id": 1
    }
}
```
**含义**：服务器向玩家询问行动指令  
**说明**：  
* hand_no：下棋动作序号
* 玩家收到此询问消息后，需在规定时间内发出行动消息，并回填 hand_no

## 行动消息
```
{
    "msg_name" : "action",
    "msg_data" : {
        "hand_no" : 1,
        "team_id" : 10011,
        "player_id" : 1,
        "chessman" : {
            "id" : 301,
            "squareness" : [
                {"x" : 0, "y" : 0},
                {"x" : 0, "y" : 1},
                {"x" : 0, "y" : 2}
            ]
        }
    }
}
```
**含义**：玩家向服务器发出行动指令  
**说明**：  
* chessman是指玩家所下棋子，包含id（棋子编号）和squareness（构成棋子的方块坐标），chessman内容空表示玩家无棋可下，告知服务器该玩家结束游戏
* 玩家只能在收到询问消息后，回复此消息

## 通知消息
```
{
    "msg_name" : "notification",
    "msg_data" : {
        "hand_no" : 1,
        "team_id" : 10011,        
        "player_id" : 1,
        "chessman" : {
            "id" : 301,
            "squareness" : [
                {"x" : 0, "y" : 0},
                {"x" : 0, "y" : 1},
                {"x" : 0, "y" : 2}
            ]
        }
    }
}
```
**含义**：服务器把玩家的行动指令广播给所有客户端  
**说明**：玩家的行动指令是服务器纠正后的行动指令，比如：玩家发出的行动指令是错误的或者超时没有做出行动的，服务器会纠正为该玩家无动作（chessman内容为空），然后广播给所有客户端（包括该玩家自身的客户端）

## 游戏结束消息
```
{
    "msg_name" : "game_over",
    "msg_data" : {
        "teams": [
            {
                "team_id" : 10011,
                "score" : 200,
                "players" :[
                    {
                        "player_id":1, 
                        "left_chessman": [{"id": 101}, {"id": 200}], 
                        "left_squareness" : 100
                    },
                    {
                        "player_id":3, 
                        "left_chessman": [{"id": 101}, {"id": 200}], 
                        "left_squareness" : 100
                    }
                ]
            },
            {
                "team_id" : 10088,
                "score" : 200,
                "players" : [
                    {
                        "player_id":2, 
                        "left_chessman": [{"id": 101}, {"id": 200}], 
                        "left_squareness" : 100
                    },
                    {
                        "player_id":4, 
                        "left_chessman": [{"id": 101}, {"id": 200}], 
                        "left_squareness" : 100
                    }
                ]
            }
        ]
    }
}
```
**含义**：游戏结束时，服务器广播给所有客户端的结果消息  
**说明**：  
* score：团队的总分
* left_chessman：所剩棋子id列表
* left_squareness：所剩小方块总数


