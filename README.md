# 免费 V2Ray 节点

这里整理 V2Ray 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-05 20:15:21
- 节点数量：27
- 最低 TCP 延迟：33 ms（香港）
- 国家/地区：德国、意大利、瑞典、美国、荷兰、西班牙、香港
- 定时更新：**08:00、20:00**
- 节点协议：VMess、VLESS、Trojan、Shadowsocks。

## 订阅入口

| 文件 | 地址 | 用途 |
| --- | --- | --- |
| Base64 订阅 | [sub.txt](https://raw.githubusercontent.com/nichecer/v2ray-node-share/main/sub.txt) | 在兼容的 V2Ray 客户端中添加订阅 |
| 明文节点 | [nodes.txt](https://raw.githubusercontent.com/nichecer/v2ray-node-share/main/nodes.txt) | 按需复制单条节点并导入 |

### 订阅二维码

![V2Ray 订阅二维码](sub.svg)

## 节点延迟

延迟信息最多显示25个，订阅后查看全部节点

| 节点名称 | 国家/地区 | 协议 | TCP 延迟 |
| --- | --- | --- | ---: |
| 🇭🇰 香港_01 | 香港 | VLESS | 33 ms |
| 🇺🇸 美国_01 | 美国 | VLESS | 150 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 193 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 223 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 230 ms |
| 🇩🇪 德国_04 | 德国 | SS | 235 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 237 ms |
| 🇩🇪 德国_05 | 德国 | SS | 238 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 257 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 262 ms |
| 🇩🇪 德国_07 | 德国 | VLESS | 263 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 267 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 267 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 268 ms |
| 🇪🇸 西班牙_01 | 西班牙 | VLESS | 268 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 269 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 272 ms |
| 🇩🇪 德国_02 | 德国 | VLESS | 274 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 274 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 275 ms |
| 🇩🇪 德国_06 | 德国 | VLESS | 275 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 276 ms |
| 🇸🇪 瑞典_02 | 瑞典 | VLESS | 279 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 312 ms |
| 🇺🇸 美国_02 | 美国 | VLESS | 349 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://8b17beac-b143-447d-aa68-14cbb121a602@8.217.1.203:8443?&security=reality&flow=xtls-rprx-vision&pbk=74P0QFvaK6B13rHsxR_t0lqRlg4YLuORD4VaHr5Jd38&sid=0bf55f64&fp=chrome&sni=www.apple.com&type=tcp&headerType=none&host=www.apple.com&path=%2F#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_01
vless://b04e1509-b825-4846-b4b3-6cf5ddcbc7dd@47.88.32.228:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.multacom.com&fp=chrome&pbk=ElpVaaoycOQUIFphpkOXoGG0D-v4vRyYYRT4sS_S3TI&sid=71cb51c8561c952a&type=tcp&headerType=none#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
vless://75af387f-99c5-47a8-9f1b-1eb9703a5707@aisplay.ais.co.th:80?encryption=none&security=none&type=ws&host=d3ovxdam53bl8f.cloudfront.net&path=%2Fpro#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.171.1:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://86420b69-84f9-4726-ab17-fb0a7bc05d8f@31.58.191.93:443?encryption=none&security=reality&sni=n4.fernstatic.com&pbk=0MSoevDfxrS1SB5IVdzFT2sMmicWY3Q1FjgZWbqsvXo&sid=3b1a6acf74e481e7&type=xhttp&path=%2F#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.143.169:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_05
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
vless://4201786b-d99b-4147-a5f0-20d47acddb81@196.196.149.18:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=4935e4t.de25.h1clayd.click&fp=chrome&pbk=MzgB17ZFbKqs8pbC3EscTzHid_ENc-k_Cp6nXl-2knw&sid=6976d670818644cc&type=tcp&headerType=none&host=4935e4t.de25.h1clayd.click#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_07
vless://792adb6f-cf3d-0001-92a7-018295ec24e6@94.228.222.89:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=key-master-saver.com&fp=chrome&pbk=6VMgXXhZdJCiOG05EyK_zTHh00kpFGrZJeZIEPgqhjY&sid=1c3e8241a8743df9&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@196.242.3.9:443?encryption=none&security=reality&sni=c12d96t.es7.h1clayd.click&fp=chrome&pbk=9XQoqN7-WFqEQyy7qCfnduEISTbInIc3O-JOCB7PM2w&sid=81aa48dc17a132ee&type=tcp&headerType=none&host=c12d96t.es7.h1clayd.click&path=%2F#%F0%9F%87%AA%F0%9F%87%B8%20%E8%A5%BF%E7%8F%AD%E7%89%99_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
vless://3f053e97-3329-459c-bf20-d8c74ca7d03a@95.81.123.150:8443?encryption=none&security=reality&sni=make-academy.ru&fp=firefox&pbk=oRgfT_i7AzI-jnMtdxD1rUTQPTYZYQT2azgGN4xyMWs&sid=11fabcaec9235f38&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
vless://fa68695f-0b9a-444b-9c7a-654cdc44203d@bd5102t.de21.nodegate.club:443?&security=reality&pbk=Pqksz2cHOdZzR5-8MJtxfGVNDyoDStc2TatTgB3_33c&sid=f1e461de00591667&fp=firefox&sni=bd5102t.de21.nodegate.club&type=xhttp#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_06
vless://2d0e52a0-2600-46a2-9b98-14ac868ce341@196.196.148.227:443?encryption=none&security=reality&sni=6d0d3ct.se5.h1clayd.shop&fp=firefox&pbk=N9wHuvC1zMMFD704if4BR6IkKfSXDSraM4QvDs6Dk2k&sid=5d790b096b251cd7&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
vless://e7fcb8cf-318b-0002-bf77-890dda2ca769@94.185.83.38:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=key-master-saver.com&fp=chrome&pbk=6VMgXXhZdJCiOG05EyK_zTHh00kpFGrZJeZIEPgqhjY&sid=1c3e8241a8743df9&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_02
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@196.242.10.38:443?encryption=none&security=reality&sni=15b171g.nl7.h1clayd.click&fp=chrome&pbk=zbz--PMjcIC4Ggr3j-ibDf0fzXRTj0lM_HzjPJyMkVE&sid=50a749f0eccb628c&type=grpc&authority=&serviceName=5b79e8a94241&mode=gun#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@153.56.230.6:443?encryption=none&security=reality&sni=0592efg.us8.h1clayd.click&fp=edge&pbk=cO3wYHISTeorXcM8ffaDCDdqZ-olBQL-GyZqb-W7rTk&sid=bd8f712209a9c283&type=grpc&authority=&serviceName=99f2107b03f8&mode=gun#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_02
```

## 反馈

欢迎在 Issues 反馈失效链接和导入问题，请说明客户端版本及错误提示，不要提交个人密码或私有订阅。

请遵守所在地法律法规及服务条款，谨慎通过公共代理传输敏感信息。

## 各平台客户端下载

### Windows

| 客户端 | 下载地址 |
| --- | --- |
| v2rayN | [GitHub 发布页](https://github.com/2dust/v2rayN/releases) |
| Hiddify | [GitHub 发布页](https://github.com/hiddify/hiddify-app/releases) |

### Android

| 客户端 | 下载地址 |
| --- | --- |
| v2rayNG | [GitHub 发布页](https://github.com/2dust/v2rayNG/releases) |
| Hiddify | [GitHub 发布页](https://github.com/hiddify/hiddify-app/releases) |

### iOS / iPadOS

| 客户端 | 下载地址 |
| --- | --- |
| Shadowrocket（小火箭） | [App Store](https://apps.apple.com/us/app/shadowrocket/id932747118) |

### macOS

| 客户端 | 下载地址 |
| --- | --- |
| v2rayN | [GitHub 发布页](https://github.com/2dust/v2rayN/releases) |
| Hiddify | [GitHub 发布页](https://github.com/hiddify/hiddify-app/releases) |

### Linux

| 客户端 | 下载地址 |
| --- | --- |
| v2rayN | [GitHub 发布页](https://github.com/2dust/v2rayN/releases) |
| Hiddify | [GitHub 发布页](https://github.com/hiddify/hiddify-app/releases) |

下载时选择对应系统和处理器架构的安装包。App Store 的可用地区和价格以商店页面为准。
