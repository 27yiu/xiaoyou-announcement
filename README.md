# 拼多多小幽自动发货助手 · 远程公告源

这个仓库只放一个文件：`announcement.json`。软件会定时拉取它，把内容显示在「关于」页和顶部横幅上。

## 一、公告地址（已填进软件）

```
https://gh-proxy.com/https://raw.githubusercontent.com/27yiu/xiaoyou-announcement/main/announcement.json
```

说明：这台机器所在网络**直连 GitHub 和 jsDelivr 都不通**（实测报「指定的网络名不再可用」），所以地址前面套了一层 gh-proxy 加速。备用地址：

```
https://raw.githubusercontent.com/27yiu/xiaoyou-announcement/main/announcement.json
https://cdn.jsdelivr.net/gh/27yiu/xiaoyou-announcement@main/announcement.json
```

以后如果换了网络环境、直连 GitHub 正常了，可以在「系统设置 → 公告源地址」里换回上面两个短地址。

## 二、怎么发公告（网页上改，不用装任何东西）

1. 打开 https://github.com/27yiu/xiaoyou-announcement/blob/main/announcement.json
2. 点右上角铅笔图标编辑
3. 在 `announcements` 数组里加一条对象，或者改已有那条
4. 拉到页面底部点 **Commit changes** 提交
5. 软件 10 分钟内自动更新；想立刻生效就点「检查更新」

想删公告就直接删掉对应的对象，提交即可。

## 三、字段说明

| 字段 | 说明 |
| --- | --- |
| `id` | 唯一标识，不要重复，建议 `日期-序号`，如 `20261204-01` |
| `title` | 公告标题，列表里显示的粗体字 |
| `content` | 公告正文 |
| `level` | 只有三种：`info`（蓝）、`warning`（黄）、`danger`（红） |
| `published_at` | 发布时间，格式 `2026-12-04 21:30`，中间是空格不是 T |
| `latest_version` | 最新版本号，比软件自身版本高才会提示更新 |
| `download_url` | 点更新时跳转的地址，可以放网盘链接 |
| `release_notes` | 更新说明，显示在更新提示里 |

## 四、注意事项

- `latest_version` 不要写得比实际版本高，否则打开软件就一直提示更新
- `announcements` 里越新的放越前面，页面按数组顺序展示
- 提交后 CDN 有缓存，用「检查更新」按钮强制拉取最快
- 必须是合法 JSON：多一个逗号、少一个引号都会导致整份公告解析失败
- 首次冷启动走代理可能要 8 秒以上，偶尔会显示「拉取超时」，过 10 分钟自动重试就好
