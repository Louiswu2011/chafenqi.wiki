本章节将会介绍查分器NEW提供的开放API接口，分为公共API、舞萌DX和中二节奏API三大部分，请按需求阅读API文档。
# DevToken
使用查分器NEW开放API需要先向开发者 @louiswu2011 申请开发者Token，小窗联系说明需求即可。

获得的DevToken格式如下：

`Df-JeWZ5TgnfrPO1a9NufjdVStsUxFUui-Whh-fjpS4-FUHVFxBTBuL1HhxINacs`

所有涉及用户数据的API均需要在Header的Authorization字段中添加Bearer token，请求头示例：

`Authorization: Bearer Df-JeWZ5TgnfrPO1a9NufjdVStsUxFUui-Whh-fjpS4-FUHVFxBTBuL1HhxINacs`

# 公共API
### /api/resource
