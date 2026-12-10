# 免费 V2Ray 节点

这里整理 V2Ray 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-10 20:15:23
- 节点数量：30
- 最低 TCP 延迟：37 ms（香港）
- 国家/地区：LT、俄罗斯、德国、意大利、波兰、瑞典、美国、芬兰、荷兰、韩国、香港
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
| 🇭🇰 香港_01 | 香港 | VLESS | 37 ms |
| 🇩🇪 德国_04 | 德国 | VLESS | 177 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 190 ms |
| 🇩🇪 德国_03 | 德国 | SS | 200 ms |
| 🇩🇪 德国_05 | 德国 | VLESS | 201 ms |
| 🇩🇪 德国_01 | 德国 | VLESS | 219 ms |
| 🇩🇪 德国_02 | 德国 | SS | 220 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 223 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 229 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 230 ms |
| 🇩🇪 德国_06 | 德国 | VLESS | 231 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 234 ms |
| 🇮🇹 意大利_05 | 意大利 | SS | 239 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 242 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 246 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 247 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 250 ms |
| 🇱🇹 立陶宛_01 | LT | VLESS | 261 ms |
| 🇫🇮 芬兰_01 | 芬兰 | VLESS | 271 ms |
| 🇺🇸 美国_01 | 美国 | VLESS | 275 ms |
| 🇵🇱 波兰_01 | 波兰 | VLESS | 289 ms |
| 🇮🇹 意大利_02 | 意大利 | SS | 296 ms |
| 🇵🇱 波兰_02 | 波兰 | VLESS | 322 ms |
| 🇺🇸 美国_02 | 美国 | VLESS | 355 ms |
| 🇷🇺 俄罗斯_01 | 俄罗斯 | VLESS | 1228 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://8b17beac-b143-447d-aa68-14cbb121a602@8.217.1.203:8443?&security=reality&flow=xtls-rprx-vision&pbk=74P0QFvaK6B13rHsxR_t0lqRlg4YLuORD4VaHr5Jd38&sid=0bf55f64&fp=firefox&sni=www.apple.com&type=tcp&headerType=none&host=www.apple.com&path=%2F#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_01
vless://4d8c4a3b-eb7a-47ee-b0a6-18597bca5c11@212.17.225.65:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=ger10.starmy.store&fp=firefox&pbk=KASPzF7HJ8RvVh__wZLlxOTjBAe0hht2T1Tof-Ib3Bw&sid=7a0120ca0e48b68d&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@13.141.51.162:443?encryption=none&security=reality&sni=55661dt.nl9.hopnode.icu&fp=firefox&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY&sid=e1fe01eaac657173&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.88:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
vless://eb5391dc-2b87-4141-9f8a-ce6956d8f979@168.119.97.118:443?encryption=none&security=reality&sni=images.apple.com&fp=chrome&pbk=PCJTnX1bXxTj1kovn7SkKDWblbYkT4NAxhbHn_0Xw3E&sid=ef94fb929a&spx=%2F23e407b78105c99%3FTELEGRAM--B2Hub-B2Hub-B2Hub-B2Hub-B2Hub-B2Hub-B2Hub-B2Hub-B2Hub-B2Hub--TELEGRAM&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_05
vless://2b884bbc-5674-4360-a782-62189b5ec314@130.78.23.12:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=de3.global-cdn.org&fp=firefox&pbk=bg_o5_i-5MSy-t3CB3iyqIeI8Uqyy_wTP2kheJCXngg&sid=f7d0420b8ab26060&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
ss://MjAyMi1ibGFrZTMtY2hhY2hhMjAtcG9seTEzMDU6OHlPM0FOV2VmdXVHczFsUktYRUNRQTFGRWh4bFdGVjJwcFFNY0JhWm81WT0=@47.254.149.216:443#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
vless://688af678-b53f-4759-ac5f-d97b2371527d@185.134.203.106:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=1.3.3.7&fp=firefox&pbk=fNfokzklCF4l_c8k8PciOCjm5ecNoF_sNLjEtaO-xzI&sid=db04ce8bdb8900f1&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
vless://5cc1ab60-c507-4dc8-ab31-83b5c2ee5a92@mcde.67resserv67.info:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=mcde.67resserv67.info&fp=chrome&pbk=4hvjCaGIMlFeWxMYoAWTNHQOaZkGvGQREOjB3Unn7iE&sid=29455a3a790acbd0&spx=%2F&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_06
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@13.141.36.136:443?encryption=none&security=reality&sni=fc82dfx.nl8.h1clayd.click&fp=ios&pbk=dtO7khFLUkpFDQOtNzo4Th4hJKLoPSY2VtD_9k4Hgiw&sid=7b2b1a14a6e0630d&type=xhttp&path=%2F0616f2d729aa&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.45:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
vless://d15522ca-4673-47a8-8b05-fdbb00cc2ab1@136.148.219.215:443?security=reality&type=tcp&packetEncoding=xudp&sni=samtalsrum.mooo.com&fp=firefox&flow=xtls-rprx-vision&pbk=W_Gh2SipeptUT6nDrxghHTWJRx4Je0A0VWEa3GZZmDc&encryption=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@185.81.164.139:443?encryption=none&security=reality&sni=bdc5a0t.lt3.h1clayd.click&fp=firefox&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%B9%20%E7%AB%8B%E9%99%B6%E5%AE%9B_01
vless://92be0508-c375-42d1-a2ed-717ac362fd73@185.223.57.105:443?encryption=none&security=reality&sni=b7fc52g.fi16.safetunn.shop&fp=firefox&pbk=gNzfcjuvYxhC5lvUYrr_c4g4PvM0P8fHPU2onruZWTo&sid=7876171ef1d2a639&type=grpc&authority=&serviceName=a27238d690f1&mode=gun#%F0%9F%87%AB%F0%9F%87%AE%20%E8%8A%AC%E5%85%B0_01
vless://990bf436-f1b9-4e7f-857d-14378acc4ae5@104.16.148.244:8080?type=ws&host=free.nadun.store&path=/#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
vless://69c4d58e-b232-4668-97d7-b43d96b739fb@77.83.198.35:443?security=reality&type=tcp&packetEncoding=xudp&sni=6a64d6t.pl5.hopnode.icu&fp=firefox&flow=xtls-rprx-vision&sid=ade1cf236f098397&pbk=zb7e7wBLOKv3Ow-N1KB15TKVTB886ZPsigbK-25h0TA&encryption=none#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_02
vless://e3a5bf36-5607-4fc7-bd56-a11d335e204b@45.92.143.22:443?encryption=none&security=reality&sni=95e489t.pl17.hopnode.icu&fp=chrome&pbk=tLuVW5LqFhQhjS23o7qxFzBABF_wqm_IOz_G9oKcoz4&sid=1463e3da6fb051f8&type=tcp&headerType=none&host=95e489t.pl17.hopnode.icu#%F0%9F%87%B5%F0%9F%87%B1%20%E6%B3%A2%E5%85%B0_02
vless://45e66283-51ea-4184-8104-bef27b73b989@196.196.148.234:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=8cc3e3t.us12.safetunn.shop&fp=firefox&pbk=7rABrs8l4TeQlyUefECf3FZ4nj4qoTIM8lsgKQ6UpjI&sid=0fce982486ad9e62&type=tcp&headerType=none#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_02
vless://ca416814-a49f-4994-8558-b0475df6b217@46.8.220.11:443?encryption=none&security=reality&sni=tvsportslive.fr&fp=chrome&pbk=xMdXe0EI3-KyvXxNfAVrSXJzBhTcmQ5735LfwlByq1Q&sid=4a6efd81&type=tcp&headerType=none#%F0%9F%87%B7%F0%9F%87%BA%20%E4%BF%84%E7%BD%97%E6%96%AF_01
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
