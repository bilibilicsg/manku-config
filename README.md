# 漫库远程配置

App 启动或从后台切回时拉取本仓库的 `config.json`（约 5 分钟内生效，CDN 缓存较久时最多十几分钟）。

## 怎么改

手机浏览器打开 https://github.com/bilibilicsg/manku-config/blob/main/config.json
→ 右上角铅笔图标 → 改内容 → `Commit changes`（提交到 main）。

App 会依次尝试：

1. `raw.githubusercontent.com/bilibilicsg/manku-config/main/config.json`
2. `fastly.jsdelivr.net/gh/bilibilicsg/manku-config@main/config.json`
3. `gcore.jsdelivr.net/...`、`gh-proxy.com/...`

全部失败时用上一次成功的缓存，所以断网不会误停服。

## 字段

| 字段 | 作用 |
| --- | --- |
| `enabled` | `false` = 所有用户打开 App 只看到「服务暂停中」，无法进入 |
| `message` | 停服页显示的话 |
| `latestVersion` | 最新版本号（如 `0.7.1`），大于用户本机版本就弹更新 |
| `apkUrl` | 新 APK 的下载地址（GitHub Release 资产直链） |
| `changelog` | 更新弹窗里的更新内容 |
| `forceUpdate` | `true` = 不更新不让用 |
| `minVersion` | 本机低于这个版本时强制更新 |
| `announcement.id` | 公告唯一 id；换新 id 才会再弹一次 |
| `announcement.title/body` | 公告标题和正文，`\n` 换行 |

## 常用操作

**临时停服**：`"enabled": false`。

**发公告**：改 `announcement`，**id 必须换一个新的**（例如 `2026-12-10-fix`），否则已点过「知道了」的用户不会再看到。

**推新版本**：CI 打完包后，在 https://github.com/bilibilicsg/manku/releases 建一个 `v0.7.1` 的 Release，上传签名 APK，然后改 `latestVersion` 为 `0.7.1`、`apkUrl` 指向该资产。

**强制更新**：`forceUpdate: true`，或把 `minVersion` 提到新版本号。
