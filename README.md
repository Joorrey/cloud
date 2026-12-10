# 九阳神功 · 云端自动更新包（可选，真·无人值守）

**这个包解决的是：手机出门在外、电脑完全不开机，数据仍然每天自动更新。**

原理：GitHub Actions 每天北京时间 18:30 自动在云端跑一次更新 → 把最新 `data/bundle.json` 提交到仓库 → GitHub Pages 发布 → 手机打开网址（或「添加到主屏幕」）自动拉到全量最新数据。手机不需要电脑、不需要同一 WiFi，用流量也行。

> 如果你只想零部署，直接用上一级的 `九门复盘_独立版_手机.html` 就够了：它打开页面时浏览器自己直连行情源补最新交易日。云端包的价值在于**严格按日定时 + 一次补齐所有缺席日 + 可离线 PWA**。

## 部署一次，之后不用管（约 5 分钟）

1. 新建 GitHub 仓库（公开仓库才能免费用 Pages + Actions），把本 `cloud/` 目录里的**所有文件**上传（含 `.github/` 隐藏目录，注意别漏）。
2. 仓库 **Settings → Actions → General → Workflow permissions** 选 **Read and write permissions**（否则 Actions 不能 push 数据）。
3. **Settings → Pages → Build and deployment** 选 **Deploy from a branch** → `main` / `root`。
4. **Actions** 页找到「每日收盘后自动更新行情数据」→ 点 **Run workflow** 手动跑一次验证；成功后 Pages 地址一般是 `https://你的用户名.github.io/仓库名/`。
5. 手机浏览器打开该地址 → 菜单「**添加到主屏幕**」，之后像 App 一样一点就开，永远最新、断网也能看（Service Worker 缓存）。

之后每个交易日 18:30（北京时间）云端自动跑；节假日 / 休市 / 接口异常时脚本自动跳过，不改坏历史数据。可在 Actions 页看每次运行日志。

## 目录说明

| 文件 | 作用 |
|---|---|
| `index.html` | 手机版前端（内嵌 12-10 全量快照作离线兜底，打开时自动拉 `data/bundle.json`） |
| `data/bundle.json` | 前端完整数据：5117 只票、涨停日、连板段、梯队、七板关系（Actions 每天更新） |
| `data/core_data.json` | Python 侧核心数据，Actions 增量写入这个 |
| `update.py` / `data_source.py` | 公开行情源 + 收盘封板判定（akshare 主 / 腾讯备 / CSV 兜底） |
| `rebuild_board7.py` | 每周/每日重算七板龙头梯队 |
| `make_bundle.py` | 把 core_data 转成前端 bundle（含市值随收盘价刷新） |
| `.github/workflows/daily.yml` | 定时任务定义 |
| `manifest.webmanifest` / `sw.js` / `icon.svg` | PWA：添加到主屏幕 + 离线缓存 |

## 两个如实说明

- **时区**：cron 用 UTC，`30 10 * * 1-5` = 北京 18:30。A 股 15:00 收盘，18:30 数据已稳定。想改时刻自己调 cron（北京时间 = UTC + 8）。
- **GitHub 出境网络**：Actions 主机在境外，个别时候访问境内行情接口可能慢或失败。脚本三级降级（akshare 新浪 → 腾讯批量 → 本地 CSV），全失败就静默跳过、保持原数据，不会写坏。若连续多天没更新，可在 Actions 页看日志，或把 `九门复盘_独立版_手机.html` 的「云端地址」清空，让手机直连行情源自己补最新一日。

## 和单文件独立版的关系

两者**共用同一套数据与口径**。单文件版的设置中心里填了本包的 Pages 地址后，即使你把 HTML 存在手机本地用 `file://` 打开，也会优先从云端拉全量最新数据 —— 等于「离线单文件 + 云端每日同步」双保险。

---

数据来源：akshare（新浪财经）/ 腾讯行情公开接口。历史行情统计与复盘辅助，不构成投资建议；数据可能延迟，以交易所官方为准。
