# 免费 V2Ray 节点

这里整理 V2Ray 客户端可导入的节点 URI 和订阅，提供固定入口、导入说明和更新信息。

## 本次更新

- 最近成功整理：2026-12-01 20:15:23
- 节点数量：38
- 最低 TCP 延迟：28 ms（新加坡）
- 国家/地区：EE、GE、墨西哥、德国、意大利、新加坡、法国、波兰、瑞典、美国、荷兰、西班牙、香港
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
| 🇸🇬 新加坡_01 | 新加坡 | VLESS | 28 ms |
| 🇭🇰 香港_02 | 香港 | VLESS | 65 ms |
| 🇭🇰 香港_01 | 香港 | VLESS | 166 ms |
| 🇺🇸 美国_04 | 美国 | VMESS | 196 ms |
| 🇳🇱 荷兰_08 | 荷兰 | VLESS | 201 ms |
| 🇲🇽 墨西哥_01 | 墨西哥 | VLESS | 201 ms |
| 🇳🇱 荷兰_04 | 荷兰 | VLESS | 208 ms |
| 🇳🇱 荷兰_03 | 荷兰 | VLESS | 211 ms |
| 🇫🇷 法国_01 | 法国 | VLESS | 222 ms |
| 🇳🇱 荷兰_02 | 荷兰 | VLESS | 224 ms |
| 🇪🇪 爱沙尼亚_01 | EE | VLESS | 235 ms |
| 🇸🇪 瑞典_02 | 瑞典 | VLESS | 243 ms |
| 🇳🇱 荷兰_01 | 荷兰 | VLESS | 246 ms |
| 🇸🇪 瑞典_01 | 瑞典 | VLESS | 249 ms |
| 🇮🇹 意大利_07 | 意大利 | SS | 250 ms |
| 🇮🇹 意大利_03 | 意大利 | SS | 262 ms |
| 🇮🇹 意大利_08 | 意大利 | SS | 266 ms |
| 🇮🇹 意大利_04 | 意大利 | SS | 267 ms |
| 🇮🇹 意大利_09 | 意大利 | SS | 269 ms |
| 🇮🇹 意大利_06 | 意大利 | SS | 271 ms |
| 🇮🇹 意大利_10 | 意大利 | SS | 274 ms |
| 🇮🇹 意大利_11 | 意大利 | SS | 274 ms |
| 🇮🇹 意大利_01 | 意大利 | SS | 278 ms |
| 🇪🇸 西班牙_01 | 西班牙 | VLESS | 287 ms |
| 🇮🇹 意大利_05 | 意大利 | VLESS | 294 ms |

[查看完整延迟数据](latency.json)

## 免费节点列表

节点列表最多显示25个，订阅后查看全部节点

```text
vless://9195e0f1-f466-4e69-838f-a95519b5d45e@122.9.123.248:44306?security=reality&type=tcp&packetEncoding=xudp&sni=dl.google.com&fp=firefox&flow=xtls-rprx-vision&sid=c11a9913&pbk=qzoG-cG8dG_C1T2tsWnWgooE9eekntARY0fVGIyg4Fg#%F0%9F%87%B8%F0%9F%87%AC%20%E6%96%B0%E5%8A%A0%E5%9D%A1_01
vless://9bed887b-155e-4730-b9a3-9cc7528a3c86@107.149.82.48:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.17173.com&fp=chrome&pbk=JZmMksHj7k4gItNqXK-VD7-AJFk7t_JbJiBfOC5ZiTg&sid=ffd2b2c83602c884&type=tcp&headerType=none#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_02
vless://ead3595f-4020-4e76-a3ec-c248e1a2f2f7@free.fugui.lol:47396?encryption=none&flow=xtls-rprx-vision&security=reality&sni=swdist.apple.com&fp=chrome&pbk=IjWYbHNrZb3UCQxsTJyekEOA3tHq42L6Jw3O8MmLYVQ&sid=fa514b83&type=tcp&headerType=none#%F0%9F%87%AD%F0%9F%87%B0%20%E9%A6%99%E6%B8%AF_01
vmess://eyJhZGQiOiIxNzIuMjQ1LjEwNi4yMzYiLCJhaWQiOjAsImFscG4iOiIiLCJmcCI6IiIsImhvc3QiOiJkb3duLWNkbi5kaW5ndGFsay5jb20iLCJpZCI6Ijk0YjgwNGZhLWY3ZjAtNDEwNS05NTQ0LWVjNjY3Yzg3NmJlZSIsIm5ldCI6InRjcCIsInBhdGgiOiIveCIsInBvcnQiOjIzNTY3LCJwcyI6IvCfh7rwn4e4IOe+juWbvV8wNCIsInNjeSI6ImF1dG8iLCJzZWN1cml0eSI6ImF1dG8iLCJzbmkiOiIiLCJ0bHMiOiIiLCJ0eXBlIjoiaHR0cCIsInYiOiIyIn0=
vless://86420b69-84f9-4726-ab17-fb0a7bc05d8f@31.58.191.93:443?encryption=none&security=reality&sni=n4.fernstatic.com&pbk=0MSoevDfxrS1SB5IVdzFT2sMmicWY3Q1FjgZWbqsvXo&sid=3b1a6acf74e481e7&type=xhttp&path=%2F&mode=auto#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_08
vless://5445f463-c444-47f7-aeb6-9800b6f89715@40.233.14.223:61263?security=reality&type=tcp&packetEncoding=xudp&sni=www.cloudflare.com&fp=chrome&flow=xtls-rprx-vision&sid=1f2519bb96e5589c&pbk=U7t4RFE9MSMtC-o1DoJ8pYzKMfgVpTg6ZhTTknBrVkU#%F0%9F%87%B2%F0%9F%87%BD%20%E5%A2%A8%E8%A5%BF%E5%93%A5_01
vless://e3b4183a-a631-4afa-ba34-e092ed662b6c@data2.inboxlv.app:443?security=reality&type=tcp&packetEncoding=xudp&sni=data2.inboxlv.app&fp=firefox&flow=xtls-rprx-vision&pbk=12UHjWCU_BNIkRmxt-6QKAuVuSIFzoS2jkN1BIMzGjM&encryption=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_04
vless://e3b4183a-a631-4afa-ba34-e092ed662b6c@data6.inboxlv.app:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=data6.inboxlv.app&fp=firefox&pbk=12UHjWCU_BNIkRmxt-6QKAuVuSIFzoS2jkN1BIMzGjM&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_03
vless://e894c08a-fecc-46f5-bf03-c95d0274c79d@f5c43cg.nl2.h1clayd.click:443?security=reality&type=grpc&mode=gun&serviceName=76abc13840ec&packetEncoding=xudp&sni=f5c43cg.nl2.h1clayd.click&fp=firefox&sid=2fb4dfb30416d611&pbk=2p1j0MkcII1A6YP0G_WBbebJLK19UByMc-1QwABiJlo#%F0%9F%87%AB%F0%9F%87%B7%20%E6%B3%95%E5%9B%BD_01
vless://e3b4183a-a631-4afa-ba34-e092ed662b6c@data4.inboxlv.app:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=data4.inboxlv.app&fp=firefox&pbk=12UHjWCU_BNIkRmxt-6QKAuVuSIFzoS2jkN1BIMzGjM&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_02
vless://d6f86ea2-e932-4ee8-aa54-e5203d42c173@31.58.212.76:8443?security=reality&type=tcp&packetEncoding=xudp&sni=frames.larchstatic.com&fp=chrome&flow=xtls-rprx-vision&sid=8c5d1aac44870976&pbk=wnFfa53eVYfaa1v98XRqL69tON4bzHRjTN0lA0w50BM&encryption=none#%F0%9F%87%AA%F0%9F%87%AA%20%E7%88%B1%E6%B2%99%E5%B0%BC%E4%BA%9A_01
vless://848951d4-c5a5-484c-897d-d777929bcdc2@2.26.124.209:443?security=reality&type=tcp&packetEncoding=xudp&sni=gateway.icloud.com&fp=firefox&flow=xtls-rprx-vision&sid=54325343&pbk=aykMwW19tGa685HLa9yI8FDTH567ovT4KipCSUHEySk&encryption=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_02
vless://cfa7fab8-9aef-4291-b4a2-9b0fd464457a@185.134.203.106:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=1.3.3.7&fp=chrome&pbk=fNfokzklCF4l_c8k8PciOCjm5ecNoF_sNLjEtaO-xzI&sid=db04ce8bdb8900f1&type=tcp&headerType=none#%F0%9F%87%B3%F0%9F%87%B1%20%E8%8D%B7%E5%85%B0_01
vless://8786e3f7-8cac-4a17-a555-f3845291a476@179.253.80.135:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=se.waterof.shop&fp=chrome&pbk=OZEdJ7M0PBA7Np0hdAiHRLDTN9cAiWM2o-8t9nVyOlQ&type=tcp&headerType=none#%F0%9F%87%B8%F0%9F%87%AA%20%E7%91%9E%E5%85%B8_01
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.54:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_07
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.36:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_03
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.63:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_08
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.90:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_04
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.72:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_09
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.81:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_06
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.18:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_10
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.27:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_11
ss://YWVzLTI1Ni1nY206WlJwZ2FCZUd4dEVOSVhndmhwa1pCS3o5R25XUlMyZFljeDlPK2EyaXdOND0=@202.50.253.99:19999#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_01
vless://4201786b-d99b-4147-a5f0-20d47acddb81@196.196.148.90:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=7aa271t.es9.h1clayd.click&fp=chrome&pbk=ZSmetD4e9QG5CiXhniHg5HJB68L4kwbgAkJmMHtVwEE&sid=42426c882c5fcd41&type=tcp&headerType=none#%F0%9F%87%AA%F0%9F%87%B8%20%E8%A5%BF%E7%8F%AD%E7%89%99_01
vless://d6f86ea2-e932-4ee8-aa54-e5203d42c173@217.60.57.76:8443?encryption=none&flow=xtls-rprx-vision&fp=chrome&headerType=none&pbk=17-fqcIIoH1zjdxdokN-V7uOGx4aHzggiApZKyLXqQM&security=reality&sid=c41e35299956dfb4&sni=glyphs.larchstatic.com&type=tcp#%F0%9F%87%AE%F0%9F%87%B9%20%E6%84%8F%E5%A4%A7%E5%88%A9_05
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
