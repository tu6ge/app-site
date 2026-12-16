# tu6ge-apps-site

各 App 的技术支持页和隐私政策，纯静态 HTML，部署在 Cloudflare Pages。

## 目录

| App | 中文 | English |
|---|---|---|
| 云朵拼音 | `/pinyin/`、`/pinyin/support/`、`/pinyin/privacy/` | — |
| 成语星球 | `/chengyu/support/`、`/chengyu/privacy/` | — |
| 意景 Ideascape | `/ideascape/support/`、`/ideascape/privacy/` | `/en/ideascape/support/`、`/en/ideascape/privacy/` |
| 大炮 vs 小兵 Cannons vs Soldiers | `/cannons/support/`、`/cannons/privacy/` | `/en/cannons/support/`、`/en/cannons/privacy/` |
| 二顶一 Duo Strike | `/duostrike/support/`、`/duostrike/privacy/` | `/en/duostrike/support/`、`/en/duostrike/privacy/` |

所有页面共用根目录的 `styles.css`。`_headers` 和 `_redirects` 是 Cloudflare Pages 的配置文件。

`app-ads.txt` 是 Google AdMob 的授权卖家文件，必须放在域名根目录。AdMob 会从 App Store 上的「开发者网站」（营销网址）所在域名抓取它，所以用 AdMob 的 App 要把营销网址设成本站域名。

## Cloudflare Pages 设置

- Framework preset：None
- Build command：留空
- Build output directory：`/`

## 维护

App 增加联网、广告、统计 SDK、内购、iCloud 或新的系统权限时，要同步修改对应的隐私政策，更新页面上的日期，并核对 App Store Connect 里的「App 隐私」标签。
