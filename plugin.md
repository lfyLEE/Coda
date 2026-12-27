# Coda 音乐 · 插件源配置指南

> 适用于开源聚合音乐 App **Coda**（macOS / iPhone / iPad，类 Apple Music 界面）。
> 通过添加「插件源」，可以在 App 内安装网易云、QQ、酷狗、汽水、波点、Apple Music、YouTube、B 站等音源插件。

---

## 一、Coda 是什么

Coda 是一款开源的原生 SwiftUI 音乐客户端，把多个音乐平台的曲库合并到同一界面中搜索、收藏与播放：

- 支持平台：网易云音乐、QQ 音乐、酷狗音乐、汽水音乐、波点音乐、Apple Music、YouTube、Bilibili、Emby、WebDAV 等（靠插件扩展）。
- 分发方式：macOS 从 GitHub Releases 下载 `.zip`；iOS / iPadOS 为未签名 IPA，需用 AltStore / SideStore 以自己的 Apple ID 自签安装。
- **无插件时**也能调用各平台官方接口做基础搜索；**装了插件后**才能解锁完整的取流、登录、歌单同步等能力。

---

## 二、什么是「插件源」

Coda 的插件以 `.codaplugin` 包（本质是 ZIP）分发。为了方便一键安装与更新，社区把这些插件打包成一个 **`index.json` 清单**，托管在 GitHub 上——这个清单地址就是「插件源」。

在 App 里填入插件源地址后，Coda 会拉取清单，列出所有可装插件，点一下即可安装、更新。

> 与上游「GJY1026 插件源」相同的 raw 直链模式：插件包地址指向 GitHub raw，**推送后立即生效，不等 CDN 缓存**。

---

## 三、推荐插件源地址（可同时添加多个）

### 源 A：GJY1026 官方主源（上游，更新最活跃）

GitHub 直链（主）：

```
https://raw.githubusercontent.com/GJY1026/coda-plugins/main/index.json
```

自建镜像（备用，国内更顺畅，边缘缓存最多滞后 5 分钟）：

```
https://coda-plugins-bot.2849846457.workers.dev/index.json
```

- 包含 **14 个插件**：Apple Music、映匣、YouTube、YouTube Music、Bilibili、Emby、酷我、汽水、网易云、酷狗、QQ、波点、Spotify、咪咕。
- 适合：想跟上游最新版本、需要 Apple Music 换区 / 跨区收藏等高级玩法。

### 源 B：meizijiu-18 衍生源（插件更多，含国内备用地址）

主地址（GitHub raw 直链）：

```
https://raw.githubusercontent.com/meizijiu-18/coda-plugins/main/index.json
```

国内备用地址（走 gh-proxy 转发，不用加速器也能下载）：

```
https://gh-proxy.org/raw.githubusercontent.com/meizijiu-18/coda-plugins/main/index-ghproxy.json
```

jsDelivr CDN 地址（同一仓库的 CDN 分发，国内访问顺畅，但有缓存延迟）：

```
https://cdn.jsdelivr.net/gh/meizijiu-18/coda-plugins@main/index.json
```

- 包含 **18 个插件**：在源 A 基础上额外增加「我的服务器（Navidrome / Jellyfin）」「网易云播客」「WebDAV 网盘」「ASMR 基佬中心」。
- 适合：网络环境直连 GitHub 困难、或需要连自己 NAS / 服务器音源的用户。
- 说明：raw 直链与 gh-proxy 备用推送后立即生效；jsDelivr 版有边缘缓存，刚发布的新版可能要等几小时才出现。

### 源 C：Bilibili 专用源（FeoEarth 官方维护）

```
https://raw.githubusercontent.com/FeoEarth/Codaplugin_Bilibili/main/index.json
```

- 由 B 站插件作者 FeoEarth 自己维护的仓库，只收录 Bilibili 插件。
- 适合：想第一时间拿到 B 站插件最新版（音乐区、热歌、合集、多 P 视频、短信 / 扫码登录、收藏夹同步）的用户；直连困难时同样可套 `gh-proxy.org` 前缀使用。

> **只要对应仓库不被删除，插件源地址长期有效。**

---

## 四、在 Coda App 中添加插件源（步骤）

1. 打开 Coda，进入 **设置 → 插件**（或首页 / 侧边栏的「插件」入口）。
2. 选择 **「添加插件源」**。
3. 把上面任意一条 `index.json` 地址完整粘贴进去并确认。
   - 直连困难 / 报 `HTTP 429`（raw 对同一出口 IP 有频率限制，移动网络常见）时，**换用镜像或 gh-proxy 备用地址**。
4. 进入刚添加的插件源，会看到插件列表，按需点 **安装**。
5. 安装完成后回到首页 / 搜索页，顶部或平台切换处即可看到新装的音源，扫码或导入凭证登录对应平台账号即可使用。

> 手机端重新进入插件源即可看到最新内容；raw 直链更新后立即生效，无需等缓存。

---

## 五、当前可用插件一览（快照，以 App 内清单为准）

| 插件 | 版本 | 登录方式 | 说明 |
| --- | --- | --- | --- |
| 网易云音乐 | 1.1.0 | 网易云 App 扫码 / 网页 / 短信 | 搜索、歌单、取流、歌词 |
| QQ 音乐 | 1.1.0 | 手机 QQ 扫码（QQ 互联） | 搜索、歌单、取流，支持加密格式下载 |
| 酷狗音乐 | 1.1.0 | 酷狗音乐 App 扫码 | 搜索、歌单、取流（另带酷狗歌词源） |
| 汽水音乐 | 1.1.1 | 网页 / 短信登录 | 搜索、歌单、取流 |
| 波点音乐 | 1.0.2 | — | 搜索、歌单、取流 |
| Apple Music | 5.5.3 | 网页会话登录 | 换区播放、四档音质、跨区收藏同步（FairPlay 曲目自动换同录音取流） |
| 映匣 | 2.4.0 | 无需登录 | 六通道聚合取流，跨平台歌曲先认录音再换源 |
| YouTube | 1.3.30 | 可游客 / 可登录 | YouTube 音轨取流，可收藏公开播放列表 |
| YouTube Music | 1.2.9 | 登录 | 自带 `updateURL`，上游出新版可自更新 |
| Bilibili | 1.2.6 | 短信 / 扫码 | 音乐区、热歌、合集与多 P 视频 |
| Emby | 1.0.6 | 服务器账号 / Emby Connect | 连自己的 Emby 服务器 |
| 我的服务器 | 1.1.1 | 服务器账号 | 连自己的 Navidrome / Jellyfin，两个音源可同时登录 |
| 酷我音乐 | 1.20.6 | — | 搜索、歌单、取流 |
| 咪咕音乐 | 0.9.7 | 短信验证码 / 通行证扫码 | 搜索、取流（音质虚标会自动退回上一档） |
| Spotify | 1.0.4 | — | 搜索与元数据 |
| WebDAV 网盘 | 1.0.0 | WebDAV 地址 / 账号 | 连坚果云、Nextcloud、群晖、AList 等，浏览文件夹、搜全目录、同名歌词自动匹配 |
| 网易云播客 | 1.0.0 | 扫码 / 网页 / 手机号 | 搜索、推荐、热门与分类节目，登录可读订阅 |

> 上表为快照版本，**实际版本与描述以 App 内插件源清单为准**。

---

## 六、登录与使用提示

- **搜索 / 浏览不需要登录**；登录决定的是「播放」与「同步歌单 / 收藏」。
- 未登录时部分平台只能试听免费曲目，登录后才解锁会员音质与付费曲目。
- 会员音质受账号权限限制，**插件不绕过付费 / 会员墙**，拿不到完整曲目的歌只给试听片段。
- QQ 音乐扫码请用「手机 QQ」（QQ 互联二维码），QQ 音乐 App 的扫一扫识别不了。
- Apple Music 插件的设置都在 Coda 搜索框输指令调出，支持换区 / 跟随账号地区。

---

## 七、常见问题（FAQ）

**Q1：添加插件源后列表为空 / 一直转圈？**
- 多半是 `raw.githubusercontent.com` 被墙或触发了 `HTTP 429`。改用镜像（源 A 备用）或 gh-proxy 备用地址（源 B 备用）。

**Q2：安装插件时报「校验失败 / SHA256 不一致」？**
- 换用另一条插件源地址（主 ↔ 备）重试；主备清单内容与 SHA256 完全相同，只是转发通道不同。

**Q3：插件装好了但播放不了 / 只有试听片段？**
- 先在对应插件里扫码登录自己的账号；会员歌曲需要对应平台会员才能拿到完整流，插件不会绕过。

**Q4：插件多久更新一次？**
- raw 直链推送后立即生效；部分插件（如 YouTube Music）自带 `updateURL`，App 会自动提示更新。

**Q5：想删某个插件源怎么办？**
- 在 设置 → 插件 → 插件源列表里左滑 / 长按删除对应地址即可，已装插件不受影响。

---

## 八、注意事项

- Coda 与上述音乐平台均无官方关联，插件通过非官方接口接入，**使用前请了解相关平台服务条款**。
- 插件不收集遥测、不上传播放统计，在线功能只连接你选定的平台。
- 本指南整理时间：2026-12-27，地址与版本可能随上游仓库变化，以仓库 README 为最终准。
- 参考仓库：
  - 上游主源：<https://github.com/GJY1026/coda-plugins>
  - 衍生源：<https://github.com/meizijiu-18/coda-plugins>
  - Bilibili 专用源：<https://github.com/FeoEarth/Codaplugin_Bilibili>
