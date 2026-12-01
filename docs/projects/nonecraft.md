# Nonecraft

> 类型：Minecraft 服务端工具（免安装）
> 项目名：Nonecraft
> 主包名：`org.endlessmc.nonecraft`
> 状态：完善版本支持、完善日志功能

## 最终目标

做一个“假服务端”：不启动真实的世界与游戏逻辑，只模拟 Minecraft 服务端的握手、状态查询和登录响应，用来展示 MOTD、图标、在线人数与维护信息，并记录所有 ping / 登录尝试。

适合放在维护页、白名单前置、活动宣传页，或者用来观察谁在扫服。

## 技术路线（参考）

### 平台与构建

| 项 | 取值 |
| --- | --- |
| 语言 | Java 8 |
| 构建 | Maven |
| 运行 | Java 8 及以上任意版本 |
| 目标 | 模拟 Java 版服务端；基岩版参考 Geyser 的转换方式 |

### 需要模拟的行为

1. **核心与版本**
   - 客户端 ping 时，与 MOTD、图标一起返回。
   - Java 版只需修改响应包中的字段；允许加入的客户端版本通常是一个区间。
   - 基岩版需要参考 Geyser 如何把 Java 版服务器数据发给基岩客户端。

2. **MOTD 与图标**
   - 显示在客户端多人游戏列表中。
   - 图标可选；MOTD 是支持格式化文本的双行文本。
   - 支持 MiniMessage 格式，可参考 MiniMOTD。

3. **拒绝加入的文本**
   - 客户端尝试进入时返回的一行或多行文本。
   - 同样支持 MiniMessage，可参考 LibertyBans 的拒绝提示。

### 日志

记录两类请求：`PING` 与 `JOIN`。

| 字段 | 说明 |
| --- | --- |
| 时间 | `YYYY-MM-DD hh:mm:ss` |
| IP 地址 | 请求来源 |
| 类型 | `PING` / `JOIN` |
| 客户端版本 | 如 1.7.10、1.12.2、1.19.2、1.21.4 等；PING 和 JOIN 一般都能拿到 |
| 客户端类型 | ModLoader，如 Vanilla、Forge、Fabric 等；一般 JOIN 时能拿到 |
| 玩家名 | 如 `MCSans`、`KittySans` 等；一般 JOIN 时能拿到 |
| 解析地理位置 | 由 IP 解析得到，需在配置中启用 |

- 存放目录与格式可配置，默认使用 CSV。
- 日志写入要考虑并发与刷盘频率，避免被高频 ping 拖垮。

### 地理位置解析

- 默认使用 GeoLite2 的 mmdb。
- 支持 `city` 与 `country` 两种模式，分别对应 `GeoLite2-city.mmdb` 和 `GeoLite2-country.mmdb`，也允许用户自备 mmdb。
- 可选启用 `ip2ad.csv`，手动填写 `IP,地址`；启用时优先级高于其他方案。

### MOTD / 拒绝文本占位符

| 占位符 | 含义 |
| --- | --- |
| `%geo%` | 配置中 IP 转地理位置的结果，MOTD 与拒绝消息均可用 |
| `%country%` | 由 `GeoLite2-country.mmdb` 转换的结果 |
| `%city%` | 由 `GeoLite2-city.mmdb` 转换的结果 |
| `%client-version%` | 客户端游戏版本 |
| `%client-core%` | 客户端 ModLoader |
| `%time%` | 当前时间 |
| `%player%` | 玩家名 |

## 待办

- [ ] 完善版本支持
- [ ] 完善日志功能
- [ ] 明确支持的游戏版本区间与协议差异
- [ ] 设计配置结构与占位符解析

## 待确认

- 是否只做 Java 版，还是同时做基岩版（需要 Geyser 协议知识）。
- 日志默认目录与轮转策略。
- 在线人数是固定值、随机值，还是从别处读取。
