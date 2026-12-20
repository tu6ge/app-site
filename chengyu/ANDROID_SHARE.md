# 成语星球 · 分享与下载链接（Android 改造说明）

## 1. 背景

iOS / 站点已统一为两套 HTTPS 链接：

- 详情分享：已安装打开成语详情；未安装进落地页选商店  
- 海报二维码：已安装打开 App 首页；未安装进下载页选商店  

域名：`https://app-site-8oq.pages.dev/`  
站点仓库：`tu6ge-apps-site`

Android 应对齐同一套 URL，避免双端分享出去的是两套链接。

## 2. 两种链接

| 场景 | URL | 已安装 | 未安装 |
|------|-----|--------|--------|
| 成语详情页分享 | `https://app-site-8oq.pages.dev/chengyu/idiom/?t={成语}` | 打开该成语详情 | 落地页 + 四店 |
| 课程海报二维码 | `https://app-site-8oq.pages.dev/chengyu/download/` | 打开 App 首页 | 下载页 + 四店 |

`t` 为成语原文，需 URL 编码。

示例：

```text
https://app-site-8oq.pages.dev/chengyu/idiom/?t=%E7%94%BB%E8%9B%87%E6%B7%BB%E8%B6%B3
https://app-site-8oq.pages.dev/chengyu/download/
```

## 3. 自定义 Scheme（与 iOS 对齐）

| 用途 | URL |
|------|-----|
| 打开成语详情 | `chengyuplanet://idiom/{成语}` |
| 仅打开 App | `chengyuplanet://open` |

正式「已安装打开」应靠 App Links（HTTPS）；scheme 作兼容补充。

## 4. 商店常量

| 商店 | URL |
|------|-----|
| App Store | `https://apps.apple.com/app/id6825685699` |
| 小米 | `https://m.malink.cn/s/6fABra` |
| 三星 | `https://galaxystore.samsung.com/detail/000009390971` |
| 荣耀 | `https://appgallery.huawei.com/app/C104602747` |

## 5. Android 改造清单

### 5.1 详情分享

`EXTRA_TEXT` 末尾追加详情 HTTPS 链接：

```kotlin
val shareLink = "https://app-site-8oq.pages.dev/chengyu/idiom/?t=" +
    Uri.encode(idiomText)
val body = buildDetailText(idiom) + "\n\n" + shareLink
```

### 5.2 海报二维码

二维码内容改为：

```text
https://app-site-8oq.pages.dev/chengyu/download/
```

不要带 `t`，不要生成详情 scheme。

### 5.3 接收链接

- HTTPS `/chengyu/idiom/?t=` → 打开对应成语详情  
- HTTPS `/chengyu/download/` → **只打开 App 首页**，不要进成语详情  
- `chengyuplanet://idiom/...` → 详情  
- `chengyuplanet://open` → 首页  

### 5.4 App Links

在 `https://app-site-8oq.pages.dev/.well-known/assetlinks.json` 声明包名与签名（需 Android 提供 SHA-256）。

`AndroidManifest` 对以下 path 设置 `autoVerify=true` 的 https intent-filter：

- `/chengyu/idiom`  
- `/chengyu/download`  

`download` 的处理：**打开 App 即可，禁止导航到成语详情。**

## 6. 测试建议

1. 未安装：详情链接 / 下载链接 → **iOS 直接进 App Store**（不再先跳自定义 scheme，避免「无法打开」打断跳转）；Android 先尝试唤起，约 1.4s 后再按 UA 跳对应商店。落地页仍保留四店按钮作兜底。App 已在架即可，不要求新版本上架。 
2. 已安装且 App Links 通过：详情链接 → 详情；下载链接 / 海报码 → 首页  
3. `t` 缺失或词库没有 → 安全降级；无效链接也会尽快跳商店  
4. 微信内打开时 App Link / 自动跳转可能被拦，落地页四店按钮仍应可用  

## 7. 不在范围

- 安装完成后自动跳回分享时的那个成语  
