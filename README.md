# GKD-Subscription

基于 [GKD](https://github.com/gkd-kit/gkd)（基于无障碍的自定义屏幕点击安卓应用）的个人订阅规则仓库。

## 订阅地址

```
https://raw.githubusercontent.com/michael0668/GKD-Subscription/refs/heads/main/sub.json5
```

在 GKD 中：**首页 → 订阅 → 添加订阅**，粘贴上述地址即可。

## 规则说明

本订阅包含三部分规则：

### 1. 自定义应用规则（apps）

根据手机已安装的用户级应用，从 [Lin-arm/GKD_subscription](https://github.com/Lin-arm/GKD_subscription) 提取匹配的应用规则，并加入本人的自定义规则，共 **44 个应用**。主要覆盖：

| 应用 | 规则组数 |
|------|---------|
| 微信 | 46 |
| 哔哩哔哩 | 34 |
| 抖音 | 31 |
| 拼多多 | 26 |
| 支付宝 | 26 |
| QQ | 22 |
| 小红书 | 19 |
| 淘宝 | 16 |
| 京东 | 14 |
| WPS Office / 闲鱼 | 11 |
| …（其余 33 个应用） | 1~9 |

> 其中微信、主题商店、酷安额外包含本人的自定义规则（小程序视频广告跳过、关闭弹窗卡片、酷安开屏广告跳过），与提取规则互补、无冲突。

### 2. 全局规则（globalGroups / categories）

整合自 [Lin-arm/GKD_subscription](https://github.com/Lin-arm/GKD_subscription)，用于拦截通用开屏广告、更新提示、青少年模式弹窗等：

| 全局规则 | 说明 |
|----------|------|
| 开屏广告-全局 | 关闭打开应用时的开屏广告 |
| 更新提示-全局 | 关闭应用的更新弹窗 |
| 青少年模式-全局 | 关闭应用的青少年模式弹窗 |

分类（categories）：开屏广告、青少年模式、更新提示、评价提示、通知提示、权限提示、局部广告、全屏广告、分段广告、功能类、其他。

## Skill（规则生成助手）

本仓库附带一个 `gkd-rule-generator` skill，位于 `skills/gkd-rule-generator/`，用于自动化生成 gkd 规则：

| 文件 | 作用 |
|------|------|
| `SKILL.md` | 核心工作流指导 |
| `scripts/parse_snapshot.py` | 快照解析脚本（解压 zip / 读 json，定位关闭、跳过按钮） |
| `references/gkd-format.md` | gkd 选择器语法与规则 JSON 结构参考 |

**用法**：在支持 skill 的 AI 工具（如 WorkBuddy）中加载该 skill，然后提供手机快照压缩包（`.zip`，含 `.json` 节点树与 `.webp` 截图），即可自动定位目标按钮并生成对应规则。

## 更新日志

- **v12** (2026-11-27)：微信「全屏广告-小程序弹窗广告」新增文字「关闭」按钮规则（小程序 WebView 内的 HTML 文本节点，不可点击，改用 `clickCenter` 坐标点击；快照 1795755875812）。
- **v11** (2026-11-26)：酷安「开屏广告」新增跳过规则（`ad_container` 内由广告 SDK 自绘的跳过 View，无 id/text，按结构 + 兄弟序号定位；快照 1795672595714）。
- **v10** (2026-11-13)：删除微信「小程序优惠弹窗-关闭X按钮」规则（该 X 是 WebView 内 HTML 元素，gkd 无法定位，且误触了"关闭小程序"胶囊按钮）。
- **v9** (2026-11-13)：微信「小程序优惠弹窗-关闭X按钮」改用 `clickCenter` 坐标点击（微信广告按钮对无障碍事件不响应）。
- **v8** (2026-11-13)：微信「小程序优惠弹窗-关闭X按钮」改为通用版本（移除 Activity 限定，覆盖所有小程序页面）。
- **v7** (2026-11-13)：微信新增「小程序优惠弹窗-关闭X按钮」规则（`ImageButton[desc="关闭"][clickable=true]`，AppBrandUI00）。
- **v6** (2026-11-12)：新增夸克网盘（`com.quark.clouddrive`）「关闭弹窗」规则（点 `desc="关闭"` 的 X 按钮）。
- **v5** (2026-11-12)：主题商店新增「关闭底部悬浮小弹窗」规则（点 `content_float_img_close_icon` 关闭底部悬浮广告）。
- **v4** (2026-11-12)：微信规则精简——仅保留 8 个广告跳过规则组，其余 38 个功能类/提示类规则组默认关闭。
- **v3** (2026-11-12)：根据手机已安装应用，从 Lin-arm 订阅提取 44 个应用的规则并整合（微信 46、B站 34、抖音 31、拼多多 26、支付宝 26 等）。
- **v2** (2026-11-12)：整合 Lin-arm 全局规则（categories + 3 条 globalGroups），全局规则全部启用。
- **v1** (2026-11-12)：初始版本。包含主题商店、微信两条自定义规则。

## 致谢

- [gkd-kit/gkd](https://github.com/gkd-kit/gkd) — 强大的自定义屏幕点击工具
- [Lin-arm/GKD_subscription](https://github.com/Lin-arm/GKD_subscription) — 全局规则来源

## 免责声明

本规则仅供学习交流使用，请勿用于商业或非法用途。
