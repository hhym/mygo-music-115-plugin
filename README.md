# MyGo Music 115网盘插件（pan115）

给 [MyGo Music](https://github.com/egoist/mygo-music)（葫芦音乐 / 千千静听同源内核）写的 115 网盘音源插件：把网盘当曲库，文件夹是专辑，文件夹里的音频是曲目，走 115 直链播放，不转存、不占本地。

- 版本：1.0.4
- 安装包：[dist/pan115-1.0.6.zip](dist/pan115-1.0.4.zip)
- 也收录在合集仓库 [hhym/mygo-music-plugins](https://github.com/hhym/mygo-music-plugins)

## 界面

音乐分类：文件夹和音频随机配黑胶唱机封面。

![音乐](docs/screenshots/music-covers.png)

我的音乐：每个专辑文件夹一张封面，副标题显示网盘路径。

![我的音乐](docs/screenshots/my-music.png)

## 安装

把 `dist/pan115-1.0.6.zip` 解压到 MyGo Music 的插件目录：

- Windows：`%APPDATA%\MyGo Music\plugins\pan115\`
- macOS / Linux：对应 App 的 `plugins/pan115/`

解压后目录里应有 `plugin.json`、`index.js`、`README.md`、`icon.png`，重启 App 即可。

## 登录

115 网页版接口全靠 Cookie，插件提供两种方式：

1. 插件页点「登录 115 网盘」，弹出 `https://115.com/`，手机扫码登录，插件等 `UID`、`CID`、`SEID` 到齐后自动取走。
2. 设置里填「115 Cookie」：浏览器登录 115.com，开发者工具任选一个 `webapi.115.com` 请求，复制整段 `Cookie` 头粘进去。

## 功能

- 侧栏：首页 / 全部文件 / 音乐 / 听书 / 我的音乐 / 我的订阅；后三个分类靠设置里的「文件夹路径」绑定到网盘里的具体文件夹（相对根目录 CID，留空按 `音乐`、`听书`、`我的音乐` 同名文件夹找，也可直接填 cid）。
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

## 免责声明

本仓库是 MyGo Music 的**第三方 115 网盘音源插件**，与 MyGo Music 官方、与 115 科技及其关联公司**没有任何隶属、授权或合作关系**，不是官方客户端或官方插件。

- 插件运行在你自己电脑上，只用**你自己的 115 账号 Cookie** 调 115 网页版公开接口，在线播放**你自己网盘里有权限访问的文件**；不托管、不转存、不分发任何文件，不含下载/导出/批量抓取功能。
- 登录 Cookie 与直链令牌只存在**本机**插件数据目录（Windows 为 `%APPDATA%\MyGo Music\plugin-data\pan115\`），不上传、不汇总、不含任何埋点或上报逻辑。
- 115 随时可能改接口、加固风控或停服，插件可能随时失效，**不承诺可用性**；用非官方方式访问账号存在限速、风控、封号的客观风险。
- 因使用本仓库代码产生的任何直接或间接后果（账号异常、数据丢失、会员权益受损、法律风险等）由**使用者自行承担**，维护者与贡献者不承担任何责任。
- 网盘内文件版权归上传者及权利人所有，请勿用于传播或公开播放无授权内容；权利人如有异议请开 Issue，核实后会修改或下架。

完整条款见 [DISCLAIMER.md](DISCLAIMER.md)。
