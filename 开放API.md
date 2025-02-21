本章节将会介绍查分器NEW提供的开放API接口，分为公共API、舞萌DX和中二节奏API三大部分，请按需求阅读API文档。
# 接入之前...
* 服务器地址为：`http://43.139.107.206:8083`
* 使用查分器NEW开放API需要先向开发者 @louiswu2011 申请开发者Token，小窗联系说明需求即可。
* 获得的DevToken格式如下：`Df-JeWZ5TgnfrPO1a9NufjdVStsUxFUui-Whh-fjpS4-FUHVFxBTBuL1HhxINacs`
* 所有涉及用户数据的API均需要在Header的Authorization字段中添加Bearer token，请求头示例：`Authorization: Bearer Df-JeWZ5TgnfrPO1a9NufjdVStsUxFUui-Whh-fjpS4-FUHVFxBTBuL1HhxINacs`

# 公共API
## GET /api/resource/chunithm/song-list
获取当前版本中二节奏歌曲列表。
### DevToken
`不需要`
### 返回内容
见[结构体](https://github.com/Louiswu2011/chafenqi/blob/main/chafenqi/Struct/Chunithm/ChunithmMusicData.swift)
# 舞萌DX API
## POST /api/open/maimai/basic-info
返回用户舞萌DX基本信息。
### DevToken
`需要`
### 请求体
#### 属性
| 字段 | 类型 | 内容 |
|-------|------|-------------|
| username | String | 用户名 |
| qq | String | 绑定的QQ号 |
#### 示例
```json
{
    "username": "",
    "qq": "1665135004"
}
```
#### 注意事项
* username和qq可二选一进行填写，但不能均为空
### 返回内容
* `200 OK`：[OpenMaimaiBasicInfo](#openmaimaibasicinfo)
* `400 Bad Request`：请求体格式错误
* `404 Not Found`：未找到对应的用户名或QQ
## POST /api/open/maimai/filtered-info
返回用户舞萌DX筛选后信息。
### DevToken
`需要`
### 请求体
#### 属性
| 字段 | 类型 | 内容 |
|-------|------|-------------|
| username | String | 用户名 |
| qq | String | 绑定的QQ号 |
| level | String | 需要筛选的等级上下限，用-进行分隔 |
| diff | String | 需要筛选的难度 |
| constant | String | 需要筛选的定数上下限，用-进行分隔 |
| type | String | 需要筛选的谱面类型 |
#### 示例
```json
{
    "username": "",
    "qq": "1665135004",
    "level": "14+-14+",
    "diff": "EM",
    "constant": "14.8-14.9",
    "type": "D",
}
```
#### 注意事项
* username和qq可二选一进行填写，但不能均为空
* 只需提供需要筛选的字段
* 只筛选单个等级/定数时，上下限均填写同一数值即可
* 谱面类型字段中，D为DX谱，S为标准谱
### 返回内容
* `200 OK`：List\<[MaimaiBestScoreDTO](#maimaibestscoredto)\>
* `400 Bad Request`：请求体格式错误
* `404 Not Found`：未找到对应的用户名或QQ
## POST /api/open/maimai/user-info
返回用户舞萌DX玩家信息。
### DevToken
`需要`
### 请求体
#### 属性
| 字段 | 类型 | 内容 |
|-------|------|-------------|
| username | String | 用户名 |
| qq | String | 绑定的QQ号 |
#### 示例
```json
{
    "username": "",
    "qq": "1665135004"
}
```
#### 注意事项
* username和qq可二选一进行填写，但不能均为空
### 返回内容
* `200 OK`：[MaimaiPlayerInfoDTO](#maimaiplayerinfodto)
* `400 Bad Request`：请求体格式错误
* `404 Not Found`：未找到对应的用户名或QQ
# 中二节奏 API
## POST /api/open/chunithm/basic-info
返回用户中二节奏基本信息。
### DevToken
`需要`
### 请求体
#### 属性
| 字段 | 类型 | 内容 |
|-------|------|-------------|
| username | String | 用户名 |
| qq | String | 绑定的QQ号 |
#### 示例
```json
{
    "username": "",
    "qq": "1665135004"
}
```
#### 注意事项
* username和qq可二选一进行填写，但不能均为空
### 返回内容
* `200 OK`：[OpenChunithmBasicInfo](#openchunithmbasicinfo)
* `400 Bad Request`：请求体格式错误
* `404 Not Found`：未找到对应的用户名或QQ
## POST /api/open/chunithm/filtered-info
返回用户中二节奏筛选后信息。
### DevToken
`需要`
### 请求体
#### 属性
| 字段 | 类型 | 内容 |
|-------|------|-------------|
| username | String | 用户名 |
| qq | String | 绑定的QQ号 |
| level | String | 需要筛选的等级上下限，用-进行分隔 |
| diff | String | 需要筛选的难度 |
| constant | String | 需要筛选的定数上下限，用-进行分隔 |
#### 示例
```json
{
    "username": "",
    "qq": "1665135004",
    "level": "14+-14+",
    "diff": "EM",
    "constant": "14.8-14.9"
}
```
#### 注意事项
* username和qq可二选一进行填写，但不能均为空
* 只需提供需要筛选的字段
* 只筛选单个等级/定数时，上下限均填写同一数值即可
### 返回内容
* `200 OK`：List\<[ChunithmBestScoreDTO](#chunithmbestscoredto)\>
* `400 Bad Request`：请求体格式错误
* `404 Not Found`：未找到对应的用户名或QQ
## POST /api/open/chunithm/user-info
返回用户中二节奏玩家信息。
### DevToken
`需要`
### 请求体
#### 属性
| 字段 | 类型 | 内容 |
|-------|------|-------------|
| username | String | 用户名 |
| qq | String | 绑定的QQ号 |
#### 示例
```json
{
    "username": "",
    "qq": "1665135004"
}
```
#### 注意事项
* username和qq可二选一进行填写，但不能均为空
### 返回内容
* `200 OK`：[ChunithmPlayerInfoDTO](#chunithmplayerinfodto)
* `400 Bad Request`：请求体格式错误
* `404 Not Found`：未找到对应的用户名或QQ
# 结构体
## 舞萌DX
### OpenMaimaiBasicInfo

#### 属性

| 字段 | 类型 | 内容 |
|-------|------|-------------|
| nickname | String | 游戏内昵称 |
| rating | String | 当前Rating |
| records | [OpenMaimaiRatingList](#openmaimairatinglist) | B35与B15 |
| username | String | 用户名 |

#### 示例

```json
{
    "nickname": "Player123",
    "rating": "8500",
    "records": {
        "b35": [...],
        "b15": [...]
    },
    "username": "user123"
}
```

### OpenMaimaiRatingList
#### 属性

| 字段 | 类型 | 内容 |
|-------|----------------|-------------|
| b35 | List\<[MaimaiBestScoreDTO](#maimaibestscoredto)\> | B35 |
| b15 | List\<[MaimaiBestScoreDTO](#maimaibestscoredto)\> | B15 |

#### 示例

```json
{
    "b35": [
        {
            "musicId": 123,
            "levelIndex": 4,
            "type": "dx",
            "achievements": 98.76,
            "dxScore": 1234567,
            "judgeStatus": "SSS+",
            "syncStatus": "full_sync",
            "lastModified": 1645180800000
        }
    ],
    "b15": [
        // 与 b35 结构相同
    ]
}
```

### MaimaiBestScoreDTO
#### 属性

| 字段 | 类型 | 内容 |
|-------|------|-------------|
| musicId | Int | 歌曲ID |
| levelIndex | Int | 等级索引（Basic为0，以此类推） |
| type | String | 谱面类型("DX"或"SD") |
| achievements | Double | 单曲成绩 |
| dxScore | Int | 单曲DX分 |
| judgeStatus | String | 判定评级("ap"意为AP, "fcp"意为FC+等) |
| syncStatus | String | Sync评级（"fs"意为Full Sync，"fsp"意为Full Sync+等） |
| lastModified | Long | 最后修改时间戳（单位：秒） |

#### 示例

```json
{
    "musicId": 123,
    "levelIndex": 4,
    "type": "dx",
    "achievements": 98.76,
    "dxScore": 1234,
    "judgeStatus": "SSS+",
    "syncStatus": "full_sync",
    "lastModified": 1645180800
}
```

### MaimaiPlayerInfoDTO
#### 属性

| 字段 | 类型 | 内容 |
|------|------|------|
| timestamp | Long | 数据获取时间戳（Unix 时间戳，秒） |
| nickname | String | 玩家的游戏昵称 |
| trophy | String | 玩家当前展示的称号 |
| rating | Int | 玩家当前 Rating 分数 |
| maxRating | Int | 玩家历史最高 Rating 分数，暂未使用 |
| stars | Int | 玩家的星数，暂未使用 |
| charUrl | String | 玩家头像图片的 URL 地址 |
| gradeUrl | String | 玩家等级图标的 URL 地址 |
| playCount | Int | 游玩次数总计 |
| stats | String | 暂未使用 |

#### 示例

```json
{
    "timestamp": 170826480,
    "nickname": "",
    "trophy": "",
    "rating": 8500,
    "maxRating": 0,
    "stars": 0,
    "charUrl": "https://example.com/char/12345.png",
    "gradeUrl": "https://example.com/grade/master.png",
    "playCount": 1500,
    "stats": ""
}
```
## 中二节奏
### OpenChunithmBasicInfo

#### 属性

| 字段 | 类型 | 内容 |
|-------|------|-------------|
| nickname | String | 游戏内昵称 |
| rating | String | 当前Rating |
| records | [OpenChunithmRatingList](#openchunithmratinglist) | B30与R10数据 |
| username | String | 用户名 |

#### 示例

```json
{
    "nickname": "Player456",
    "rating": "16.50",
    "records": {
        "b30": [...],
        "r10": [...]
    },
    "username": "user456"
}
```

### OpenChunithmRatingList

#### 属性

| 字段 | 类型 | 内容 |
|-------|------|-------------|
| b30 | List\<[ChunithmBestScoreDTO](#chunithmbestscoredto)> | B30数据 |
| r10 | List\<[ChunithmRecentScoreDTO](#chunithmrecentscoredto)> | R10数据 |
#### 示例

```json
{
    "b30": [...],
    "r10": [...]
}
```

### ChunithmBestScoreDTO

#### 属性

| 字段 | 类型 | 内容 |
|-------|------|-------------|
| musicId | Int | 曲目唯一ID |
| levelIndex | Int | 难度等级索引 |
| score | Int | 得分 |
| rankIndex | Int | 评级索引 |
| clearStatus | String | 通关状态（clear为通关） |
| judgeStatus | String | 判定评价（均为去空格的小写） |
| chainStatus | String | 连击状态（均为去空格的小写） |
| lastModified | Long | 最后更新时间戳（秒） |
#### 示例

```json
{
    "musicId": 54321,
    "levelIndex": 3,
    "score": 1009000,
    "rankIndex": 6,
    "clearStatus": "clear",
    "judgeStatus": "alljustice",
    "chainStatus": "fullchain",
    "lastModified": 1678901300
}
```

### ChunithmRecentScoreDTO

#### 属性

| 字段 | 类型 | 内容 |
|-------|------|-------------|
| timestamp | Long | 游玩时间戳（秒） |
| track | Int | 游玩Track数 |
| musicId | Int | 曲目唯一ID |
| difficulty | String | 难度名称 |
| score | Int | 得分 |
| newRecord | Boolean | 是否新纪录 |
| judgeCritical | Int | CRITICAL判定数 |
| judgeJustice | Int | JUSTICE判定数 |
| judgeAttack | Int | ATTACK判定数 |
| judgeMiss | Int | MISS判定数 |
| noteTap | String | Tap判定统计 |
| noteHold | String | Hold判定统计 |
| noteSlide | String | Slide判定统计 |
| noteAir | String | Air判定统计 |
| noteFlick | String | Flick判定统计 |
| rankIndex | Int | 评级索引 |
| clearStatus | String | 通关状态 |
| judgeStatus | String | 判定评价 |
| chainStatus | String | 连击状态 |
#### 示例

```json
{
    "timestamp": 1678901350,
    "track": 2,
    "musicId": 987,
    "difficulty": "master",
    "score": 1007500,
    "newRecord": false,
    "judgeCritical": 1150,
    "judgeJustice": 45,
    "judgeAttack": 8,
    "judgeMiss": 2,
    "noteTap": "",
    "noteHold": "",
    "noteSlide": "",
    "noteAir": "",
    "noteFlick": "",
    "rankIndex": 5,
    "clearStatus": "clear",
    "judgeStatus": "fullcombo",
    "chainStatus": ""
}
```

### ChunithmPlayerInfoDTO

#### 属性

| 字段 | 类型 | 内容 |
|-------|------|-------------|
| timestamp | Long | 数据更新时间戳 |
| nickname | String | 玩家昵称 |
| level | String | 玩家等级 |
| trophy | String | 称号 |
| plate | String | 底板信息 |
| dan | Int | 段位等级 |
| ribbon | Int | 缎带等级 |
| rating | Double | 当前Rating值 |
| maxRating | Double | 历史最高Rating |
| rawOverpower | Double | OP值 |
| percentOverpower | Double | OP百分比 |
| lastPlayedDate | Long | 最后游玩时间戳 |
| friendCode | String | 好友代码 |
| currentGold | Int | 当前金币数量 |
| totalGold | Int | 累计金币数量 |
| playCount | Int | 总游玩次数 |
| charName | String | 角色名称 |
| charUrl | String | 角色图片URL |
| charRank | String | 角色等级 |
| charExp | Double | 角色经验值 |
| charIllust | String | 角色立绘画师名 |
| ghostStatue | Int | 幽灵雕像数量 |
| silverStatue | Int | 银雕像数量 |
| goldStatue | Int | 金雕像数量 |
| rainbowStatue | Int | 彩虹雕像数量 |

#### 示例

```json
{
    "timestamp": 1678901234,
    "nickname": "ChuniMaster",
    "level": "99",
    "trophy": "aaa",
    "plate": "",
    "dan": 15,
    "ribbon": 3,
    "rating": 16.78,
    "maxRating": 17.50,
    "rawOverpower": 2345.6,
    "percentOverpower": 98.7,
    "lastPlayedDate": 1678901200,
    "friendCode": "",
    "currentGold": 5000,
    "totalGold": 100000,
    "playCount": 1500,
    "charName": "Alice",
    "charUrl": "https://example.com/alice.png",
    "charRank": "12",
    "charExp": 0,
    "charIllust": "",
    "ghostStatue": 0,
    "silverStatue": 10,
    "goldStatue": 3,
    "rainbowStatue": 1
}
```