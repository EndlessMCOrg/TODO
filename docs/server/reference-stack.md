# 服务器基础插件栈参考

> 用途：记录现有服务器的常用插件与职责，作为 EndlessWeb、InvWhitelist、账户体系等项目的对接参考。
> 注意：这是参考清单，不代表必须全部安装。

## 账户与准入

| 插件 | 作用 |
| --- | --- |
| FastLogin / MiniXUID | 让正版玩家免密加入（原稿两词并列，具体分工待确认） |
| AuthMe Reloaded | 密码验证 |
| AuthMe Velocity | 在 Velocity 指定登录服：登录前先进登录服，登录后再送到目标服务器 |
| Floodgate | 允许无正版的基岩玩家加入正版服，打通基岩与 Java 账户 |
| VerifyMC | 网页版白名单申请，支持 Java 与基岩，提供邮箱验证与问卷 |

## 社区管理

| 插件 | 作用 |
| --- | --- |
| LibertyBans | 封禁、禁言等 |
| AQQBot | 群服消息同步、群内白名单验证等 |
| LightAntiCheat | 记录并封禁使用作弊的玩家 |
| I See You | 录制玩家行为，便于回放与取证（原稿写作 `.rpam` 格式，格式名待确认） |

## 展示与地图

| 插件 | 作用 |
| --- | --- |
| SkinsRestore | 切换皮肤（含离线皮肤）、获取玩家头颅等游戏内功能 |
| Skin System | SkinsRestore 配套的网页端皮肤管理，与 AuthMe 协同 |
| Plan | 服务器与玩家信息收集、可视化网页展示 |
| BlueMap | 服务器地形与地图的网页展示 |

## 聊天与安全

| 插件 | 作用 |
| --- | --- |
| NoChatReport | 不收集数字签名、不签名聊天信息，禁用聊天举报 |
| AntiPopup | 处理客户端“聊天不安全”提示 |

## 与各项目的对应关系

- **EndlessWeb**：账户入口可对接 AuthMe / VerifyMC；面板嵌 Plan；地图嵌 BlueMap；皮肤管理可接 Skin System。
- **InvWhitelist**：需要与 VerifyMC 的申请流程、Floodgate 的基岩账户、AuthMe 的登录态保持一致。
- **Nonecraft**：MOTD 与拒绝文案的风格可与本清单中的准入插件保持一致。
- **CherriesMC**：服务端核心侧需要确认上述插件在 LeavesMC 分支上的兼容性。
