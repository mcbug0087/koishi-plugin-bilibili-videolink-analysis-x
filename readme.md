# koishi-plugin-bilibili-videolink-analysis

[![npm](https://img.shields.io/npm/v/koishi-plugin-bilibili-videolink-analysis?style=flat-square)](https://www.npmjs.com/package/koishi-plugin-bilibili-videolink-analysis)

## Bilibili 视频链接解析插件说明 📺✨

本插件为用户提供便捷的视频链接解析服务，让聊天体验更加丰富多彩。

---

## 解析 API 配置 🔧

视频解析所需的视频信息与直链由外置解析 API 提供，可在插件配置的「网络与调试」中修改 `parseApi`：

- 默认值：`https://api.xingzhige.com/API/b_parse/`
- 可替换为自建的 [BiliParserAPI](https://github.com/mcbug0087/bili-parse-api)（PHP 或 Cloudflare Workers 部署）
- 插件会自动在地址后追加 `?url=视频链接`；如果地址本身带有查询参数，则使用 `&url=` 追加
- 也可以使用 `{url}` 占位符自定义参数名，例如 `https://your-domain/parse?link={url}`

解析 API 需要返回与 xingzhige 接口兼容的结构（`code` 为 `0`，`data` 中包含 `bvid`、`aid`、`video.title`、`video.url` 等字段）。

---

**特别提醒**

请注意，对于B站的大会员专属视频和付费视频/充电专属视频，本插件暂不支持使用登录账号的cookie来获取视频内容。

这意味着，本插件目前无法解析或提供此类视频的观看服务。

如果您尝试解析这类视频，会收到错误提示或无法获取视频信息。

我们建议您直接在B站官网来观看这些视频。

---

## 鸣谢 💖

特别鸣谢以下项目的支持：

- [@summonhim/koishi-plugin-bili-parser](https://www.npmjs.com/package/@summonhim/koishi-plugin-bili-parser)
- [BiliParserAPI](https://github.com/mcbug0087/bili-parse-api)

