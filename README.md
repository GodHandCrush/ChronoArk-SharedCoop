# 超时空方舟 · 共享小队 0.1.144 预览版

双人合作 Mod。两位玩家分别控制露西，共用队伍、牌库、背包和资源。

## 下载

| 文件 | 用途 | SHA-256 |
| --- | --- | --- |
| [SharedArk-0.1.144-preview.zip](https://github.com/GodHandCrush/ChronoArk-SharedCoop/releases/download/v0.1.144/SharedArk-0.1.144-preview.zip) | 双人联机安装包 | `63f511fd4fe54b40c8bddf7234fb37957c436d8acb289d3df341c5c15d042a86` |
| [SharedArk-0.1.144-local-test.zip](https://github.com/GodHandCrush/ChronoArk-SharedCoop/releases/download/v0.1.144/SharedArk-0.1.144-local-test.zip) | 本机双开手测 | `d10b355207c2210f62f110906e419af039f92ad9920624430e7e08094c3a3801` |

## 安装与联机

1. 退出游戏。解压联机安装包，把 `SharedArk` 文件夹放进游戏目录的 `ChronoArk_Data/StreamingAssets/Mod`。
2. 双方使用相同版本，在原版 Mod 设置中启用「共享小队」。房主选择「创建房间」，队友选择「加入房间」。两端填写同一个房间口令，保存设置后重启游戏。
3. 房主在原版标题画面选存档。队友留在标题画面，等待自动跟随。

局域网联机时，双方填房主的局域网 IPv4 和同一个端口，默认 `34820`。通过樱花穿透时，房主填 `127.0.0.1`，建立指向该地址和本地房间端口的 **TCP** 隧道。队友在地址栏填隧道的完整 `域名:公网端口`。该配置已通过本地 TCP 中继模拟；真实樱花公网线路待跨机验证。

## 本机双开

在游戏目录外完整解压手测包，双击 `PlayLocal.cmd`。首次创建两个独立游戏副本，建议预留 21 GB。P1 房主选档，P2 队友留在标题画面，两端均由玩家操作，各自使用测试档。游戏路径与日志位置见包内 `LocalTest.txt`。

此下载页提供 0.1.144 预览版。请从 Release 的 **Assets** 选上表的 ZIP。
