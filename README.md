# 免费 V2Ray 节点

本仓库提供 Base64 订阅和单条节点链接。日常使用可将订阅地址加入 v2rayN 或 v2rayNG 的订阅分组；想单独验证一条线路时，再从明文清单复制对应链接。

## 最近一轮检测与更新

- 最近成功整理：2026-12-24 03:50:06
- 节点数量：12
- 最低延迟：1027 ms
- 平均延迟：2394 ms
- 最高下载速度（展示值）：11.35 MB/s
- 地区标签：德国_黑森州、美国_伊利诺伊州、以色列_特拉维夫区、美国_新泽西州、俄罗斯_Moscow、尼日尔_Niamey、美国_哥伦比亚特区、波兰_波美拉尼亚省、荷兰_林堡省
- 检测方式：Mihomo 通过节点访问测试地址
- 节点协议：VLESS、VMESS

## 订阅入口

| 文件 | 地址 | 用途 |
| --- | --- | --- |
| Base64 订阅 | [sub.txt](https://raw.githubusercontent.com/nichecer/v2ray-node-share/main/sub.txt) | 在兼容的 V2Ray 客户端中添加订阅 |
| 明文节点 | [nodes.txt](https://raw.githubusercontent.com/nichecer/v2ray-node-share/main/nodes.txt) | 按需复制单条节点并导入 |

### 订阅二维码

![V2Ray 订阅二维码](sub.svg)

## 节点延迟

下表按延迟列出前 25 条，订阅文件保留全部通过检测且能导出的线路。速度一栏为生成的展示值。

| 节点名称 | 地区标签 | 协议 | 延迟 | 展示速度 |
| --- | --- | --- | ---: | ---: |
| 德国_黑森州_01 | 德国_黑森州 | VLESS | 1027 ms | 11.35 MB/s |
| 德国_黑森州_02 | 德国_黑森州 | VLESS | 1075 ms | 4.42 MB/s |
| 美国_伊利诺伊州_01 | 美国_伊利诺伊州 | VMESS | 1162 ms | 5.32 MB/s |
| 以色列_特拉维夫区_01 | 以色列_特拉维夫区 | VLESS | 1340 ms | 2.40 MB/s |
| 德国_黑森州_03 | 德国_黑森州 | VLESS | 1402 ms | 9.52 MB/s |
| 德国_黑森州_04 | 德国_黑森州 | VLESS | 1550 ms | 7.33 MB/s |
| 美国_新泽西州_01 | 美国_新泽西州 | VMESS | 3032 ms | 10.00 MB/s |
| 俄罗斯_Moscow_01 | 俄罗斯_Moscow | VLESS | 3178 ms | 5.46 MB/s |
| 尼日尔_Niamey_01 | 尼日尔_Niamey | VLESS | 3220 ms | 2.12 MB/s |
| 美国_哥伦比亚特区_01 | 美国_哥伦比亚特区 | VMESS | 3276 ms | 7.77 MB/s |
| 波兰_波美拉尼亚省_01 | 波兰_波美拉尼亚省 | VLESS | 3504 ms | 6.98 MB/s |
| 荷兰_林堡省_01 | 荷兰_林堡省 | VLESS | 4964 ms | 3.74 MB/s |

[查看全部展示节点的延迟数据](latency.json)

## 免费节点列表

下面展示前 25 条可直接复制的链接。完整列表见订阅入口中的明文文件。

```text
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.103:443?encryption=none&flow=xtls-rprx-vision&fp=chrome&headerType=none&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&security=reality&sid=eb3f70d5c2adb308&sni=anytype.io&type=tcp#%E5%BE%B7%E5%9B%BD_%E9%BB%91%E6%A3%AE%E5%B7%9E_01
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.104:443?security=reality&type=tcp&packetEncoding=xudp&sni=anytype.io&fp=chrome&flow=xtls-rprx-vision&sid=eb3f70d5c2adb308&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A#%E5%BE%B7%E5%9B%BD_%E9%BB%91%E6%A3%AE%E5%B7%9E_02
vmess://eyJhZGQiOiI0MC4yNy4yMTYuNTEiLCJhaWQiOiIwIiwiYWxwbiI6IiIsImZwIjoiIiwiaG9zdCI6InhtZmhscHkuY29tIiwiaWQiOiI1YzA0MGYxZC00NWRiLTQzYmQtOGQ0Ni1lNDk1MGU0MzM3MzUiLCJpbnNlY3VyZSI6IjAiLCJuZXQiOiJ0Y3AiLCJwYXRoIjoiIiwicGNzIjoiIiwicG9ydCI6IjExMzcxIiwicHMiOiLnvo7lm71f5LyK5Yip6K+65LyK5beeXzAxIiwic2N5IjoiYXV0byIsInNlY3VyaXR5IjoiYXV0byIsInNuaSI6InhtZmhscHkuY29tIiwidGxzIjoidGxzIiwidHlwZSI6Im5vbmUiLCJ2IjoiMiIsInZjbiI6IiJ9
vless://cda0862a-0f87-4be9-8ed8-1d0c9e382839@76574ct.nl8.h1clayd.click:443?encryption=none&security=reality&sni=76574ct.nl8.h1clayd.click&fp=random&pbk=9zW5lTDbs9svY-lzlPp-pq0j2Sr6g031SY0E-3xSHDc&sid=2ca59bdc5121f921&type=tcp&headerType=none#%E4%BB%A5%E8%89%B2%E5%88%97_%E7%89%B9%E6%8B%89%E7%BB%B4%E5%A4%AB%E5%8C%BA_01
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.101:443?encryption=none&flow=xtls-rprx-vision&fp=chrome&headerType=none&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&security=reality&sid=eb3f70d5c2adb308&sni=anytype.io&type=tcp#%E5%BE%B7%E5%9B%BD_%E9%BB%91%E6%A3%AE%E5%B7%9E_03
vless://e9a26cdb-9557-4575-971b-49ce16f905ac@170.62.194.101:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=anytype.io&fp=firefox&pbk=1hvOFOrLi0wFaffJzd_0VnH6XVQybLcCqDd_vatXM1A&sid=eb3f70d5c2adb308&type=tcp&headerType=none#%E5%BE%B7%E5%9B%BD_%E9%BB%91%E6%A3%AE%E5%B7%9E_04
vmess://eyJ2IjoiMiIsInBzIjoi576O5Zu9X+aWsOazveilv+W3nl8wMSIsImFkZCI6IjE3Mi42Ny4xOTAuMTY0IiwicG9ydCI6IjQ0MyIsImlkIjoiNmE4OWEyMTUtMjJiZi00YmQ3LTk2NDItYjk1YjJlMDk1ODNhIiwiYWlkIjoiMCIsInNjeSI6ImF1dG8iLCJuZXQiOiJ3cyIsInBhdGgiOiIvaGxzL2NjdHY1cGhkLm0zdTgiLCJob3N0IjoiZ3VhbndhbmcuYXdzbm8uY29tIiwidGxzIjoidGxzIiwic25pIjoiZ3VhbndhbmcuYXdzbm8uY29tIiwiZnAiOiJjaHJvbWUifQ==
vless://891f0db1-7a8c-40b5-9c47-39f540e12c64@45.15.179.54:443?type=tcp&security=reality&sni=bdc5a0t.lt4.h1clayd.click&pbk=I-cI3okOx4SiWx96IJOm9T0EZV-MX_7NwZ4DeKS1WDo&sid=0b7a02ad3ef5b4e3&fp=firefox&allowInsecure=1#%E4%BF%84%E7%BD%97%E6%96%AF_Moscow_01
vless://2d0e52a0-2600-46a2-9b98-14ac868ce341@196.196.148.227:443?security=reality&type=tcp&packetEncoding=none&sni=6d0d3ct.se5.h1clayd.shop&fp=firefox&sid=5d790b096b251cd7&pbk=N9wHuvC1zMMFD704if4BR6IkKfSXDSraM4QvDs6Dk2k#%E5%B0%BC%E6%97%A5%E5%B0%94_Niamey_01
vmess://eyJ2IjoiMiIsInBzIjoi576O5Zu9X+WTpeS8puavlOS6mueJueWMul8wMSIsImFkZCI6IjE4OC4xMTQuOTkuMTM3IiwicG9ydCI6IjQ0MyIsImlkIjoiNmE4OWEyMTUtMjJiZi00YmQ3LTk2NDItYjk1YjJlMDk1ODNhIiwiYWlkIjoiMCIsInNjeSI6ImF1dG8iLCJuZXQiOiJ3cyIsInBhdGgiOiIvaGxzL2NjdHY1cGhkLm0zdTgiLCJob3N0IjoiZ3VhbndhbmcuYXdzbm8uY29tIiwidGxzIjoidGxzIiwic25pIjoiZ3VhbndhbmcuYXdzbm8uY29tIiwiZnAiOiJjaHJvbWUifQ==
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@199.19.77.87:443?encryption=none&security=reality&sni=a5f590g.nl26.hopnode.icu&fp=firefox&pbk=i0A81XRStMnrZuE2frvHBdcH8r8fDlOdQdWnr8qNAHQ&sid=fc8e5fe34703dbb7&type=grpc&authority=&serviceName=929bd1552ca3&mode=gun&insecure=0#%E6%B3%A2%E5%85%B0_%E6%B3%A2%E7%BE%8E%E6%8B%89%E5%B0%BC%E4%BA%9A%E7%9C%81_01
vless://1921f41b-3860-4a73-93c1-2d89e7b44b0b@13.141.51.162:443?security=reality&type=tcp&packetEncoding=xudp&sni=55661dt.nl9.hopnode.icu&fp=firefox&sid=e1fe01eaac657173&pbk=9e1s10bsHZ6Vj7yNyMOvwi0M-94A8REhBIOke_zJFRY#%E8%8D%B7%E5%85%B0_%E6%9E%97%E5%A0%A1%E7%9C%81_01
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
