# 一起游

[打开旅行规划助手](https://pansy666.github.io/together-trip/)

## 三种规划方式

- [手动规划](https://pansy666.github.io/together-trip/#manual) 支持逐日选择地点和调整顺序。保存时只核对时间和路线。
- [AI 偏好推荐](https://pansy666.github.io/together-trip/#preferences) 根据时段、兴趣和选点生成路线。未配置模型时用本地规则。
- [小红书导入](https://pansy666.github.io/together-trip/#guide) 上传截图或粘贴正文，识别地点与天数后生成路线。也可以粘贴分享口令。遇到平台登录限制时，如果标题有足够的目的地信息，将提供明确标注的参考路线。截图在当前设备识别，接入模型后生成路线会发送文字。

## 独立助手

[AI 行程助手](https://pansy666.github.io/together-trip/#assistant) 支持多轮补充需求和直接保存攻略。

## 邀请朋友

点击「多人协作」后设置人数并复制邀请链接。请房主保持房间页面在线。旅伴可以单独填写出发地、可用时段、预算、兴趣和景点，提交后从「我的偏好」再次修改。可以在「最想去的景点」填入城市名和景点名，用顿号分隔。所选地点对房间成员可见。跨城安排会预留驾车和缓冲时间，未连接地图时会标注估算。生成路线前，旅伴还可以建议修改目的地、日期和天数，房主可采用。房主浏览器接收规划所需的偏好，个人对话和账单不随邀请发送。网络需支持 WebRTC。

## 个人设置

点击「接入大模型」填写自己的 DeepSeek 或高德 Web 服务 Key。验证后密钥会加密保存在当前浏览器中，可以在设置里清除。能访问该浏览器和同源页面的程序仍可能使用已保存的密钥，请只在自己信任的设备上配置。请求会消耗接口额度。高德密钥可参考[官方教程](https://lbs.amap.com/api/webservice/create-project-and-key)。

## 资料与限制

地点名称和坐标参考[公开景点资料](https://github.com/zhou5284/where_to)，按[地级区划](https://github.com/yangendi/yangendi.github.io)匹配，另含手工整理和可选高德查询。静态资料可能过时或存在坐标偏移。配图仅作示意。餐饮为城市或区域特色建议，住宿为选址与房型建议。实际开放、预约、路况、餐饮价格及住宿以出行当日核实为准。地图由 [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)提供。
