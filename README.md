# 免费 V2Ray 节点

这里整理 V2Ray 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-20 08:15:19
- 节点数量：53
- 最低 TCP 延迟：148 ms（美国）
- 国家/地区：KZ、LT、加拿大、德国、意大利、新加坡、比利时、瑞典、瑞士、美国、英国、荷兰、西班牙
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
| 🇺🇸 美国_05 | 美国 | VLESS | 148 ms |
| 🇨🇭 瑞士_01 | 瑞士 | VLESS | 161 ms |
| 🇺🇸 美国_01 | 美国 | SS | 165 ms |
| 🇨🇭 瑞士_02 | 瑞士 | VLESS | 166 ms |
| 🇩🇪 德国_09 | 德国 | VLESS | 179 ms |
| 🇺🇸 美国_02 | 美国 | VLESS | 181 ms |
| 🇩🇪 德国_02 | 德国 | VLESS | 182 ms |
| 🇩🇪 德国_12 | 德国 | VLESS | 182 ms |
| 🇩🇪 德国_03 | 德国 | VLESS | 183 ms |
| 🇨🇦 加拿大_02 | 加拿大 | VLESS | 197 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 198 ms |
| 🇸🇪 瑞典_02 | 瑞典 | VLESS | 198 ms |
| 🇧🇪 比利时_01 | 比利时 | SS | 200 ms |
| 🇩🇪 德国_01 | 德国 | SS | 206 ms |
| 🇨🇦 加拿大_06 | 加拿大 | VLESS | 208 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 210 ms |
| 🇺🇸 美国_03 | 美国 | VLESS | 210 ms |
| 🇩🇪 德国_04 | 德国 | VLESS | 215 ms |
| 🇩🇪 德国_10 | 德国 | VLESS | 219 ms |
| 🇨🇦 加拿大_03 | 加拿大 | VLESS | 223 ms |
| 🇨🇦 加拿大_04 | 加拿大 | VLESS | 224 ms |
| 🇨🇦 加拿大_01 | 加拿大 | SS | 225 ms |
| 🇸🇪 瑞典_03 | 瑞典 | VLESS | 237 ms |
| 🇬🇧 英国_02 | 英国 | VLESS | 239 ms |
| 🇺🇸 美国_04 | 美国 | VLESS | 244 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://5744e593-1cc8-48fa-b8ca-57cd494fe35b@104.18.0.181:2052?security=none&type=ws&path=%2Frain1226&host=eu02.123450908.xyz&packetEncoding=xudp#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_05
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@82.153.233.70:52014?&security=reality&flow=xtls-rprx-vision&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&fp=random&sni=cloudflare.com&type=tcp&headerType=none&host=cloudflare.com&path=%2F#%F0%9F%87%A8%F0%9F%87%AD%20%E7%91%9E%E5%A3%AB_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@76.9.109.63:19999#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_01
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@82.153.233.25:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%A8%F0%9F%87%AD%20%E7%91%9E%E5%A3%AB_02
vless://55bd4521-3f45-4749-9855-6f37d0140984@109.66.98.63:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=33999at.de22.hopnode.icu&fp=firefox&pbk=HTvcrX7gBbvxwZ_0Ok-P8fB_3tYJI_AxdnLi6qzpW2Q&sid=217d9020b82aa769&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_09
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@173.232.182.115:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&fp=random&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_02
vless://c53ea5e9-ed8b-4990-805d-7f1d6451426c@92.118.206.218:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=dur.sky-vault.top&fp=chrome&pbk=fSVfR9NB-6J6smrZlavi0GWd8JfDh0aXuEkKbtuFzUI&sid=3cbc3d737fb9c4af&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_02
vless://32fd1872-8ab2-44b8-ea16-183924347c12@aisplay.ais.co.th:80?security=none&type=ws&path=%2Fhag&host=dqui7e5fwurxg.cloudfront.net&packetEncoding=xudp#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_12
vless://9acefc01-f649-42f8-a09e-9d62414f140b@217.60.30.216:443?encryption=none&security=reality&sni=zaermkrqrd.blog-forme.ru&fp=firefox&pbk=itwNAQkP0QD5oShKeR8LDWG7mVWU4ncOHrPG6tfaxns&sid=9d05fddce9180777&type=xhttp&host=217.60.30.216&path=%2Fstream%2Fzaermkrqrd&mode=packet-up#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_03
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@178.93.212.187:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%A8%F0%9F%87%A6%20%E5%8A%A0%E6%8B%BF%E5%A4%A7_02
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@109.66.98.46:443?encryption=none&security=reality&sni=15b171g.nl7.h1clayd.click&fp=firefox&pbk=zbz--PMjcIC4Ggr3j-ibDf0fzXRTj0lM_HzjPJyMkVE&sid=50a749f0eccb628c&type=grpc&authority=&serviceName=5b79e8a94241&mode=gun#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@151.247.88.61:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_02
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@188.191.111.49:19999#%F0%9F%87%A7%F0%9F%87%AA%20%E6%AF%94%E5%88%A9%E6%97%B6_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@82.153.62.154:19999#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_01
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@178.93.212.232:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%A8%F0%9F%87%A6%20%E5%8A%A0%E6%8B%BF%E5%A4%A7_06
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@151.247.88.88:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@173.232.182.169:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&fp=random&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_03
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.101:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=anytype.io&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&sid=eb3f70d5c2adb308&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_04
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.104:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=anytype.io&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&sid=eb3f70d5c2adb308&type=tcp&headerType=none#%F0%9F%87%A9%F0%9F%87%AA%20%E5%BE%B7%E5%9B%BD_10
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@178.93.212.142:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%A8%F0%9F%87%A6%20%E5%8A%A0%E6%8B%BF%E5%A4%A7_03
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@178.93.212.160:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%A8%F0%9F%87%A6%20%E5%8A%A0%E6%8B%BF%E5%A4%A7_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@178.93.212.207:19999#%F0%9F%87%A8%F0%9F%87%A6%20%E5%8A%A0%E6%8B%BF%E5%A4%A7_01
vless://ecc0e60a-f2cc-4266-8353-b228df89730a@150.241.87.52:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=pl.galacticworld.online&fp=chrome&pbk=GBO_paFyK9FihgPMH8r_vHa4IKMkSGfvAQ2fhPK_1H4&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_03
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@176.126.194.25:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%AC%F0%9F%87%A7%20%E8%8B%B1%E5%9B%BD_02
vless://652c1a22-1b2a-42f0-8b01-16de5ca99da3@40.27.216.70:52014?encryption=none&flow=xtls-rprx-vision&security=reality&sni=cloudflare.com&pbk=JUkCK2CiHZ92Em3r49FEwQ8HXflDOnPXYWnrSmDG22s&sid=d4b7e8c1a9f2b3e5&type=tcp&headerType=none#%F0%9F%87%BA%F0%9F%87%B8%20%E7%BE%8E%E5%9B%BD_04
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
