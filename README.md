# MyGo Music 115网盘插件（pan115）

给 [MyGo Music](https://github.com/egoist/mygo-music)（葫芦音乐 / 千千静听同源内核）写的 115 网盘音源插件：把网盘当曲库，文件夹是专辑，文件夹里的音频是曲目，走 115 直链播放，不转存、不占本地。

- 版本：1.0.4
- 安装包：[dist/pan115-1.0.4.zip](dist/pan115-1.0.4.zip)
- 也收录在合集仓库 [hhym/mygo-music-plugins](https://github.com/hhym/mygo-music-plugins)

## 安装

把 `dist/pan115-1.0.4.zip` 解压到 MyGo Music 的插件目录：

- Windows：`%APPDATA%\MyGo Music\plugins\pan115\`
- macOS / Linux：对应 App 的 `plugins/pan115/`

解压后目录里应有 `plugin.json`、`index.js`、`README.md`、`icon.png`，重启 App 即可。

## 登录

115 网页版接口全靠 Cookie，插件提供两种方式：

1. 插件页点「登录 115 网盘」，弹出 `https://115.com/`，手机扫码登录，插件等 `UID`、`CID`、`SEID` 到齐后自动取走。
2. 设置里填「115 Cookie」：浏览器登录 115.com，开发者工具任选一个 `webapi.115.com` 请求，复制整段 `Cookie` 头粘进去。

## 功能

- 首页：根目录下的文件夹和音频；根目录由设置项「根目录 CID」决定
- 我的网盘：`dir:<cid>:<页>`，每页 1000 项，文件夹与音频混排，可上一级
- 专辑：按 `cid` 整夹拉取后本地筛音频；文件夹本身没音频、音频都在子文件夹里时自动扫一层
- 单曲：目录里直接点音频文件，按单曲专辑打开
- 曲目信息：`格式 · 时长 · 大小 · 上传日期`，时长取 `audio_play_long`
- 搜索、订阅、喜欢、最近收听

## 关键实现（踩过的坑）

| 坑 | 真实行为 |
| --- | --- |
| 文件夹判定 | 文件夹项也带 18 位 `pc`，必须用 `fc`：`fc=0` 文件夹、`fc=1` 文件 |
| 音乐分类 | `type=3` 不按 `cid` 生效，只能整夹 `limit=1000` 拉取后本地过滤 |
| 下载直链 | `/files/download` 的 `file_url` 在**顶层**，没有 `data` 包裹 |
| CDN 403 | `cdnfhnfile.115.com` 还要一条 `/files/download` 响应 `Set-Cookie` 下来的路径级令牌（`path=/<40位hash>/`，约 2 小时），缺了就 `403 {"message":"no cookie value"}` |
| 时长 | `/files` 返回 `play_long` / `audio_play_long`（秒），插件转毫秒给播放器 |

详细接口与限制见 [plugins/pan115/README.md](plugins/pan115/README.md)。

## 许可

仅供个人学习与自用，站点数据与账号风险自负，见 [DISCLAIMER.md](DISCLAIMER.md)。
