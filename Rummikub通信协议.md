#Rummikub Protocol

##Basic
0~105 represent the tiles
```objectivec
//104,105 are jokers, and jokers
static inline CardColor ColorForTag(NSInteger tag){
    switch (tag / 13 % 4) {
        case 0:
            return 'K';
        case 1:
            return 'B';
        case 2:
            return 'R';
        case 3:
            return 'O';
    }
    return -1;
}

static inline NSString * ColorLowerCaseFullName(char color) {
    switch (color) {
        case 'K': return @"black";
        case 'B': return @"blue";
        case 'R': return @"red";
        case 'O': return @"orange";
    }
    return nil;
}
```

##Common
1. Use CRLF as separator
2. Error message
```
{
    "error": "Validation Failed",
    "code": 1
}
```
3. Simply notify
```
{
    "notify": "Please ready!", 
    "type": "notify"
}
```
4. Updates
```
{
    // 每当有人做出动作之后群发update的消息, 此时根据turn_count, your_index, player_count来判断是轮到谁出牌
    // 用-1来当分隔符
    // if the desk_tiles == nil, means no change and the player get a card
    "desk_tiles":[1,2,3,-1,10,11,12,13], 
    "turn_count":1,
    "your_id":1~3,
    "player_count":2~4,
    "type":"update"
}
```
5. Hand Tiles
```
{
    // 返回的手牌
    "resp_hand_tiles":[7],
    "type":"response"
}
```
6. Request
```
{
    // 向服务器请求一张或者多张手牌
    "req_hand_tile":1, //14
    "type":"request"
}
```

##iOS Device as Server+Client Duty
1. Delivery every client (including self) the initial tiles
2. Delivery every update to every client

##iOS Device as Client Duty
1. Update the layout right after received updates

##Server and Client on iOS
1. Create and Exit Game
2. Reconnect for Error or Disconnect
3. Game
    4.1. Deal init cards for everyone
    4.2. Deal one card per turn
    4.3. Notify everyone about the table tiles changes
    4.4. Game infos broadcast