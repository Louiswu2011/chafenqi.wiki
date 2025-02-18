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
* `200 OK`：OpenMaimaiBasicInfo
* `400 Bad Request`：请求体格式错误
* `404 Not Found`：未找到对应的用户名或QQ
## POST /api/open/maimai/filtered-info
返回用户舞萌DX基本信息。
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
* `200 OK`：List\<MaimaiBestScoreDTO\>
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
* `200 OK`：MaimaiPlayerInfoDTO
* `400 Bad Request`：请求体格式错误
* `404 Not Found`：未找到对应的用户名或QQ
# 中二节奏 API
# 结构体
## 舞萌DX
### OpenMaimaiBasicInfo

#### 属性

| 字段 | 类型 | 内容 |
|-------|------|-------------|
| nickname | String | 游戏内昵称 |
| rating | String | 当前Rating |
| records | OpenMaimaiRatingList | B35与B15 |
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
| b35 | List\<MaimaiBestScoreDTO\> | B35 |
| b15 | List\<MaimaiBestScoreDTO\> | B15 |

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
