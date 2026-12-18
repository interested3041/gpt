# 分步安装引导页

一个纯静态的单页引导网站，帮朋友在两种操作里二选一，并照着步骤一步步完成：

- 路线 A：电脑 ChatGPT（Codex）安装教程 —— **6 步已全部补齐真实素材与配图标注**：
  1. 下载 Clash Verge（官方 Releases / 两个换源直链 / 百度网盘）
  2. 安装并导入临时订阅链接
  3. 开启系统代理并测试节点
  4. 注册自己的机场（忍者云专属链接 1 元试用 / 备用机场），复现 Clash 导入订阅过程图，附乞求表情包
  5. 下载安装 ChatGPT（Codex）并登录（海外手机号 + 代充 / Telegram 成品号 / API 中转站三家任选）
  6. 配置 CC Switch（仅 API 登录需要，支持用路线 1 / 2 的人直接跳过）
- 路线 B：手机 DSH GO 安装教程 —— **4 步已补齐真实链接与文案**（与路线 A 平行、进度独立、随时切换）：
  1. 安装 Clash Meta（安卓）/ Clash Mi（iOS）：F-Droid 官方直链 / universal 备用直链 / 与电脑同一百度网盘 / 苹果 App Store（图 1）；同样带 5 秒使用须知 gate
  2. 导入免费临时订阅并开启代理（允许 VPN）
  3. 注册自己的机场（忍者云专属 1 元试用 / 备用机场），复用机场弹窗标注图与乞求表情包
  4. 下载并安装 DSH GO（官网安卓推荐 / GitHub 安卓 arm64 / iOS 未签名 ipa / 鸿蒙未签名 hap）；提示签名自查 B 站、DSH GO 本身无需🪜、合理授权防乱扣费

朋友打开网址后直接选路线，按小步打勾；每一步都写清目标、需要打开的链接、配图、提示和完成标准。所有进度只保存在访客本机浏览器里，不需要登录、没有后端、没有统计脚本，也不收集任何个人信息。

路线 A 第 1 步与路线 B 第 1 步都带**使用须知弹窗**：进入时先弹出文明用网与免责说明（含「禁止校园网、会被学校通报」的醒目警告），同意按钮有 5 秒倒计时，同意之后才会显示下载地址；同意状态会记在本机，重置该路线进度后会重新要求同意。第 3、4 步的「文明上网、禁止校园网」提醒只是醒目的红框文字，**不读秒、无需点同意**。

两条路线的头部和首页都常驻一张「下载慢 / 打不开怎么办（电脑手机通用）」提示卡（`SITE_CONFIG.downloadTip`）：GitHub / F-Droid 慢是因为没开代理，可把链接发给任意 AI 换源，或电脑手机互传安装包。

全站链接都会自动汇总到首页的「资源速查」区块和顶栏「资源」按钮里，随时能打开或复制，不用往前翻步骤。

---

## 目录结构

```text
gptUse/
├── index.html     唯一页面：结构、样式、脚本、SITE_CONFIG 全部内联，零依赖、零构建
├── README.md      唯一说明文档（本文件）
└── assets/        背景图、表情包与步骤配图
    ├── bg-dsh.jpg                    浅色二次元背景图（1920×1080，右侧是 DSH 大肥鱼）
    ├── beg-sticker.png               第 4 步用的「拜托拜托」乞求表情包（透明底 PNG）
    ├── clash-subscribe.png           第 2 步 / 第 4 步：Clash Verge「订阅」页（带 ①②③ 标注）
    ├── clash-home-proxy.png          第 3 步：Clash Verge「首页」延迟测试与系统代理（带 ①②③ 标注）
    ├── ninjacloud-plan-popup.png     第 4 步 图 1：机场「购买套餐 → 用户中心 → 订阅」弹窗（带 ①②③④ 标注）
    ├── llmrouter-keys.png            第 5 步 图 2：LLMRouter「API 密钥」页（带 ①② 标注）
    ├── llmrouter-create-key.png      第 5 步 图 3：创建密钥弹窗（带 ①②③ 标注）
    ├── packycode-models.png          第 5 步 图 4：模型广场 / 令牌分组 / 价格（带 ①②③ 标注）
    ├── ccswitch-desktop-shortcut.png 第 6 步 图 7：cc-switch.exe 发送到桌面快捷方式（带 ①②③ 标注）
    ├── ccswitch-codex.png            第 6 步 图 5：CC Switch 的 Codex 页面（带 ①②③ 标注）
    ├── ccswitch-add-provider.png     第 6 步 图 6：添加供应商表单（带 ①②③④⑤ 标注）
    ├── llmrouter-endpoints.png       第 6 步 图 8：LLMRouter 三个 API 端点（带 ①②③ 标注）
    ├── chatgpt-login-api.png         第 5 步 登录图：使用其他方式登录 → API 密钥登录（带 ①② 标注；已去除原手绘红框/红字）
    ├── chatgpt-language-zh.png       第 5 步 语言图：General → App language → 简体中文（带 ①②③ 标注）
    └── clash-mi-ios.png              路线 B 第 1 步 图 1：Apple 用户 App Store 下载 Clash Mi 说明（带 ①② 标注）
```

要求与约定：

- **不要**放 `package.json`、`node_modules`、构建脚本、临时文件、设计稿源文件或提示词文本。
- 没有图片素材时页面会用内置浅色插画兜底，配图区显示「待补充」占位框；如果某一步明确不需要配图，在步骤里加 `hideImages: true` 即可隐藏整个配图区（当前第 1 步就是这样）。
- 不需要 npm / Node / 任何框架或 CDN，双击 `index.html` 就能离线打开。
- 标注（红框 + 序号）是页面用 CSS 按百分比画在图片上的，**没有改动原截图**；换图或改标注只需要改 `SITE_CONFIG`。
- 页面 `<head>` 里为 `assets/` 的每张图加了 `<link rel="preload" as="image">`。如果部署平台只打包静态引用的资源（不执行 JS 里的图片路径），新增图片时记得同步加一行 preload。

本地预览：直接双击 `index.html`，或把它拖进浏览器窗口。

---

## 怎么改内容：只改 `SITE_CONFIG`

打开 `index.html`，在 `<script>` 最开头找到 `const SITE_CONFIG = { ... };`。页面上的标题、路线卡片、步骤、小步、链接、登录路线卡、表情包、图片区、提示、完成标准、进度条、资源速查，全部从这一个对象渲染；增删步骤或小步后，步骤导航、解锁规则和进度百分比会自动适配，不需要改模板。

### 字段速查

| 字段 | 作用 | 示例 / 说明 |
| --- | --- | --- |
| `title` | 浏览器标签标题、顶部品牌名、首页大标题 | `'分步安装引导'` |
| `subtitle` | 首页标题下的一句说明 | 一句话写清这个页面能帮朋友做什么 |
| `backgroundImage` | 背景图相对路径 | 当前是 `'assets/bg-dsh.jpg'`；留空用内置插画兜底 |
| `contact` | 联系作者块 | `{ wechat, label, note, reminder }`；首页与完成页固定显示微信号 + 「点击复制」按钮（`copy-text`），`note`/`reminder` 支持彩色标记 |
| `downloadTip` | 下载慢通用提示 | `{ title, text }`；首页 + 每条路线头部常驻橙色提示卡，支持彩色标记 |
| `tracks[].id` | 路线唯一标识 | 英文 / 数字 / 短横线，如 `'pc-codex'`、`'phone-dshgo'` |
| `tracks[].name` | 路线名称 | 显示在首页卡片和路线顶部 |
| `tracks[].icon` | 路线图标 | `'desktop'`、`'phone'` 或 `'sparkle'` |
| `tracks[].desc` | 路线简介 | 一两句话说明适合谁、完成后能得到什么 |
| `tracks[].notice` | 路线级醒目提醒（红框） | `{ title: '使用前必读', items: ['第一条', '第二条'] }`，显示在路线头部和完成页 |
| `tracks[].steps[].id` | 步骤唯一标识（同一条路线内不要重复） | 如 `'s1'`、`'s2'` |
| `tracks[].steps[].title` | 步骤标题 | 显示在步骤条和步骤卡片 |
| `tracks[].steps[].time` | 预计时长 | 自由文本，如 `'约 5 分钟'` |
| `tracks[].steps[].goal` | 这一步的目标 | 支持手动换行 |
| `tracks[].steps[].gate` | 进入这一步前必须同意的使用须知弹窗 | 见下方「使用须知弹窗」 |
| `tracks[].steps[].substeps[]` | 小步清单 | `{ id: 'a', text: '具体操作' }`；`id` 在同一步骤内不要重复 |
| `tracks[].steps[].links[]` | 链接卡片 | `{ name: '名称', url: 'https://...', purpose: '这个链接的作用' }` |
| `tracks[].steps[].paths` | 可选：分组路线卡（如三条登录路线任选其一） | `{ title, note, items: [{ badge, title, tone, desc, bullets[], links[], disclaimer }] }`，见下方「登录路线卡」 |
| `tracks[].steps[].sticker` | 可选：乞求表情包块 | `{ src: 'assets/beg-sticker.png', alt, title, text }`，显示在目标框下方 |
| `tracks[].steps[].optional` | 可选：允许跳过本步 | `{ buttonLabel, note, confirmTitle, confirmDesc, confirmButton }`，见下方「可选跳过」 |
| `tracks[].steps[].hideLinks` | 这一步不需要链接 | 设 `true` 且 `links: []` 时显示「这一步不需要额外链接」，不显示待补充 |
| `tracks[].steps[].hideImages` | 这一步不需要配图 | 设 `true` 且 `images: []` 时隐藏整个「图文参考」区块，不显示待补充占位 |
| `tracks[].steps[].images[]` | 图片与图注 | `{ src: 'assets/step-1.png', caption: '图片说明' }`，可加 `width`/`height`/`annotations`/`fit` |
| `tracks[].steps[].warning` | 这一步的醒目警告（红框） | 一句或多句文本，例如「临时订阅随时失效」；支持彩色标记 |
| `tracks[].steps[].tip` | 注意 / 提示 | 显示在黄色提示框 |
| `tracks[].steps[].verify` | 完成标准 | 显示在绿色「怎样算完成这一步」框 |

### 给重点文字加颜色

任意文本（`substeps[].text`、`goal`、`tip`、`verify`、`warning`、`notice.items[]`、`paths` 内文字、图片标注、图片图注、表情包文案等）都可以用下面的标记给重点内容加粗 + 上色：

```text
[[red:禁止在校园网下使用代理]]
[[blue:系统代理]]
[[orange:添加供应商]]
[[green:1 元试用]]
[[pink:专属链接]]
```

- 支持 5 种颜色：`red`（红）、`blue`（蓝）、`orange`（橙）、`green`（绿）、`pink`（粉）。
- 标记会先做 HTML 转义再渲染成 `<strong class="txt-xxx">`，不会引入 HTML 注入风险；不写标记的文本保持默认颜色。
- 不要嵌套使用；文字里带冒号没有问题，例如 `[[red:提示：别泄露 Key]]`。

### 「待补充」规则

- 任何文本字段**留空**，或内容中**包含「待补充」三个字**，页面就会在该处显示醒目的黄色「待补充」标签和灰色占位说明；补齐并去掉「待补充」后，标签会自动消失。
- 链接的 `url` 为空、不是以 `http://` 或 `https://` 开头，或包含「待补充」时，不会生成可点击链接，「打开」和「复制链接」按钮会被禁用，并显示「链接地址待补充」。请填写完整的 `https://...` 地址。
- 图片的 `src` 为空或包含「待补充」时显示虚线占位框；如果填了路径但图片加载失败，会自动切换成「图片未能加载」占位，不会出现裂图。
- 路线卡片和路线顶部只要还有任意一处待补充，就会显示「待补充」徽标；全部补齐后徽标消失。

### 使用须知弹窗（`gate`）与醒目警告

给某一步加上 `gate` 后，进入这一步会自动弹出须知弹窗，**同意之前下载链接保持锁定、小步不能勾选**：

```js
gate: {
  title: '开始前请先阅读使用须知',
  intro: '本页面只是操作说明。继续之前，请确认你能遵守下面几条：',
  items: [
    '文明用网：只用于查阅学习资料、正常使用 AI 工具。',
    { text: '严禁在校园网下使用代理，违规会被学校通报并处理。', level: 'danger' },
    '需要时请改用手机热点等非校园网网络，风险与责任自负。'
  ],
  countdown: 5,                 // 同意按钮的倒计时秒数，0 表示不等待
  note: '同意后才会显示下面的下载地址；不同意会回到路线选择页。',
  agreeText: '我已阅读并同意',
  declineText: '不同意，返回'
}
```

- `items` 可以是普通字符串，也可以是 `{ text, level: 'danger' }`；`danger` 条目会用红底加粗显示。
- 点「不同意」或按 `Esc` 会回到路线选择页；点遮罩不会关闭弹窗，必须明确选择。
- 同意后写入本机进度（`tracks[路线id].gates[步骤id] = true`），刷新 / 再次进入不会重复弹窗；**重置这条路线**后会重新要求同意。
- 弹窗内容区可滚动，底部两个按钮在手机上始终可见，按钮高度 ≥44px。
- 另外两个红框提醒：`tracks[].notice`（路线级，显示在路线头部与完成页）、`steps[].warning`（步骤级，显示在步骤标题下方）。不想显示就删掉对应字段。
- 当前只有路线 A 第 1 步（`s1`）配置了 `gate`（`countdown: 5`）；第 3、4 步的文明上网 / 禁止校园网提醒是普通 `warning`，**没有读秒**。

### 登录路线卡（`paths`）

`paths` 用来展示「几选一 / 多选备用」的方案卡。每条方案自动带彩色左边框与编号徽标，内部可带说明、要点列表、链接卡片和免责声明：

```js
paths: {
  title: '安装完成后：三条登录路线（选一条）',
  note: '前两条登录成功，电脑端 ChatGPT 就已经配置好了；选第 3 条 API 登录的，下一步去配置 CC Switch。',
  items: [
    {
      badge: '路线 1',
      tone: 'sky',                    // sky / pink / green / orange，默认 blue
      title: '海外手机号 + 自己的账号登录',
      desc: '适合自己有海外手机号，或者朋友有海外手机号可以帮忙验证的情况。',
      bullets: ['要点一', '要点二：支持 [[red:彩色标记]]'],
      links: [
        { name: 'PriceAI：ChatGPT Plus 代充价格对比', url: 'https://priceai.cc/products/chatgpt-plus-recharge', purpose: '…' }
      ],
      disclaimer: '免责声明：第三方代充平台与本教程无关，不归我管；充值前请自行判断风险。'
    }
  ]
}
```

- `paths.items[].links` 里的有效链接会自动出现在首页 / 弹窗的「资源速查」里，不需要重复写到 `step.links`。
- 路线 A 第 5 步的 3 条登录路线（海外手机号 + 代充、Telegram 成品号、API 中转站三家）就是这样配置的；第 3 条里列出的三家不是三选一，而是都列出来作为备用。
- 提示：不要留空的 `links: []` 也没关系，会自动省略链接区。

### 乞求表情包（`sticker`）

```js
sticker: {
  src: 'assets/beg-sticker.png',
  alt: '拜托拜托表情包',
  title: '拜托拜托啦～',
  text: '注册时请用下面的[[pink:专属链接]]，我能拿到一点点绵薄拉新奖励，对你的价格和使用没有影响，感谢支持！'
}
```

- 显示在「这一步的目标」框下方；图片本身是透明底 PNG，铺在浅粉到浅紫的渐变圆角卡片里。
- `src` 使用相对路径（`assets/...`）；没有 `sticker` 字段就不显示。

### 可选跳过（`optional`）

```js
optional: {
  buttonLabel: '我用了路线 1 / 2，跳过这一步',
  note: '用海外手机号或成品号登录成功后，电脑端 ChatGPT 已经配置好，不需要再配 CC Switch。',
  confirmTitle: '跳过 CC Switch 配置？',
  confirmDesc: '将把这一步标记为已跳过，并直接完成本路线。如果之后想回来配置，可以在完成页重置本路线再走一遍。',
  confirmButton: '确认跳过'
}
```

- 配了 `optional` 的步骤会在步骤卡片底部显示「跳过」提示框和按钮，点击后弹出二次确认弹窗（复用重置弹窗，按钮会切换成主色「确认跳过」/ 取消文案「再想想」）。
- 确认后写入本机进度 `tracks[路线id].skipped[步骤id] = true`，该步骤按「已完成」计入进度；如果是最后一步，直接完成整条路线并进入完成页。
- 已跳过的步骤在步骤条上显示为已完成 ✅，回看时只读；完成页进度按 100% 计算。
- 「重置本路线」会清空 `skipped`，可以重新走一遍；当前路线 A 第 6 步（CC Switch 配置）配置了可选跳过。

### 资源速查（自动汇总所有链接）

- 首页路线卡片下方固定显示「资源速查」区块，按路线分组列出全部有效链接；顶栏的「资源」按钮在任何页面都能打开同一个资源速查弹窗。
- 汇总来源：每一步的 `step.links` + 每一步 `step.paths.items[].links`。只收集以 `http://` 或 `https://` 开头的有效链接，同一条路线内按 URL 去重，并标注来源（如「第 4 步 · 注册自己的机场（1 元试用 / 备用机场）」）和域名。
- **使用须知联动**：配置了 `gate` 且还没同意的那一步，它的链接会先在资源速查里锁定（显示「还有 N 个下载链接已锁定」提示，不展示下载地址）；同意须知后自动出现。去重是**按路线内部**去重，跨路线重复的链接（如临时订阅、机场链接）会在两组里各出现一次。因此两条路线都未同意时首页显示 19 个链接（两组各锁 4）；只同意路线 A 后显示 23 个；两条都同意后显示 27 个。
- 每条资源都带「打开」（新标签页）和「复制链接」按钮；弹窗支持 `Esc` 关闭、点击遮罩关闭、Tab 焦点循环与关闭后焦点还原。
- 因此新增链接只需要写进对应步骤的 `links` 或 `paths` 即可，首页和弹窗会自动同步，不需要在模板里再改一遍。

### 联系作者（微信号点击复制）

- `SITE_CONFIG.contact = { wechat, label, note, reminder }`。首页资源速查下方、以及每条路线的完成页，都会固定显示一张「联系作者」卡片：微信号 `_gptinstall` + 「点击复制」按钮。
- 复制按钮走通用的 `data-action="copy-text"`（`data-text` 为要复制的文本、`data-toast` 为提示语），与链接的 `copy-link` 共用同一套复制 / _toast_ / 「已复制」反馈逻辑；任何纯文本（微信号、口令等）都可以用它加一键复制。
- `note` 提示「加我备注来意否则不通过；可免费发所有安装包（电脑 Clash Verge / ChatGPT / CC Switch，手机 Clash Meta / Clash Mi / DSH GO 等），无需🪜」；`reminder` 提示「电脑改完 CC Switch 要重启 GPT；国外软件需开系统代理；手机 DSH GO 本身无需🪜」，两者都支持彩色标记。

### 下载慢 / 打不开通用提示（downloadTip）

- `SITE_CONFIG.downloadTip = { title, text }`，渲染成一张橙色提示卡，**首页**和**每条路线的头部**（即每个步骤页顶部）都常驻，随时可见。
- 文案要点：GitHub / F-Droid 直链慢多半是没开代理（🪜）；① 把链接发给任意 AI 换源生成国内加速直链；② 电脑手机互传（微信 / QQ）。改文案只改 `downloadTip.text`，支持彩色标记。

### 改步骤 / 小步

- 在对应路线的 `steps` 数组里修改标题、时间、目标、提示、完成标准。
- 在 `substeps` 数组里增删 `{ id, text }`。每个小步在页面上对应一个复选框，全部勾选后「下一步」才可点击；小步数量变化后，进度条和「还有 N 小步未完成」会自动重新计算。
- 增删 `steps` 数组中的步骤后，顶部步骤条会自动增减，编号自动更新。
- `id` 只用于本机保存进度，建议使用简短的英文 / 数字且不要重复。如果以后改了 `id`，旧进度里对应部分会被忽略并重新校验。
- 如果发布后把某一步的小步改多了，之前已完成的旧进度会被自动校正：路线会退回到那个还没勾完的步骤，不会出现「跳步」。

### 改链接

在对应步骤的 `links` 数组里填写，例如：

```js
links: [
  { name: '官网下载页', url: 'https://example.com/download', purpose: '进入后选择对应的系统版本下载。' }
]
```

- 每个链接会渲染成一张链接卡片，显示名称、作用说明，以及「打开」（新标签页，`target="_blank" rel="noopener"`）和「复制链接」两个按钮。
- 链接完全由 `SITE_CONFIG` 驱动，模板里没有写死任何网址。
- 链接按钮和页面模板不要直接改，只改 `SITE_CONFIG`。

当前填写的真实链接（逐字保留，未做改写）：

- Clash Verge 官方 Releases：`https://github.com/clash-verge-rev/clash-verge-rev/releases`
- 换源直链 ①：`https://gh.dpik.top/https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.6.0/Clash.Verge_2.6.0_x64-setup.exe`
- 换源直链 ②：`https://gh-proxy.com/https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.6.0/Clash.Verge_2.6.0_x64-setup.exe`
- 百度网盘：`https://pan.baidu.com/s/148U3tRbFK23tEnX2Gc9VYA?pwd=r4db`
- 临时订阅：`https://sub.universalnetwork.online/s/48a2ad2eaf02916e528e16438ed50678`
- 忍者云专属注册：`https://app5.ninjacloud.online/register?code=KQFasPbo`
- 备用机场注册：`https://url.didiaolink.top/#/desxa4?code=DDeGk4nR`
- ChatGPT 下载：`https://chatgpt.com/zh-Hans-CN/download/`
- PriceAI 代充对比：`https://priceai.cc/products/chatgpt-plus-recharge`
- LLMRouter 注册：`https://console.llmrouter.pro/register?aff=59U69XSGWTEX`
- Layso 注册：`https://layso.ai/?aff=oEGS`
- PackyAPI 注册：`https://www.packyapi.ai/register?aff=U9Nk`
- CC Switch 官网：`https://ccswitch.io/zh/`
- API 请求地址：`https://api.llmrouter.pro/v1`、`https://api.layso.ai/v1`、`https://www.packyapi.ai/v1`
- 作者微信（点击复制，非链接）：`_gptinstall`（配置在 `SITE_CONFIG.contact.wechat`，首页与完成页固定显示）

路线 B（手机）新增的真实链接：

- 安卓 Clash Meta 官方直链（F-Droid）：`https://f-droid.org/repo/com.github.metacubex.clash.meta_211036.apk`
- 安卓备用直链（universal）：`https://bucket.universalnetwork.online/clients/cmfa-2.11.30-universal.apk`
- 苹果 Clash Mi · App Store：`https://apps.apple.com/us/app/clash-mi/id6744321968`
- DSH GO 官网下载（安卓推荐）：`https://go.chimneys.ai/download`
- DSH GO 安卓 arm64：`https://github.com/ccch1mneyyy/dsh-go/releases/download/v2.1.0/dsh-go-2.1.0-arm64.apk`
- DSH GO iOS 未签名 ipa：`https://github.com/ccch1mneyyy/dsh-Go/releases/download/v2.1.0/dsh-go-2.1.0-ios-unsigned.ipa`
- DSH GO 鸿蒙未签名 hap：`https://github.com/ccch1mneyyy/dsh-Go/releases/download/v2.1.0/dsh-go-2.1.0-ohos-unsigned.hap`
- 复用电脑端：百度网盘、临时免费订阅、忍者云 / 备用机场链接（同一条 URL，资源速查按路线分组各显示一次）

### 改图片

1. 把图片放进 `assets/`，例如 `assets/step-1.png`。建议先把图片压到几百 KB 以内，手机打开更快。
2. 在对应步骤的 `images` 里填写：

```js
images: [
  { src: 'assets/step-1.png', caption: '打开后点击右上角的下载按钮。' }
]
```

- `src` 一律使用**相对路径**（`assets/...`），不要写 `D:\...` 这类本机绝对路径，也不要用外站链接。
- 图片会自动懒加载、自适应宽度、圆角显示，**单列完整展示**（不再两列并排，方便看清截图和标注）；下方显示 `caption` 图注；点击图片可放大（灯箱），手机单击任意位置即可关闭。
- 一张步骤配图对应一个 `{ src, caption }`；多张就写多个对象。不填 `images` 或 `src` 留空时会显示「待补充」占位框；如果这一步不需要配图，加 `hideImages: true`。
- 图片 `alt` 会自动取 `caption` 的文字，请把图注写成有意义的说明。

#### 给截图加「指向」标注（红框 + 序号）

在图片对象里加 `width`、`height`（原图像素尺寸）和 `annotations` 即可，页面会按百分比在图上画高亮框和序号，并在图片下方自动列出对应的文字说明；灯箱放大时标注同样保留：

```js
images: [
  {
    src: 'assets/clash-subscribe.png',
    caption: 'Clash Verge「订阅」页：左侧订阅 → 顶部输入框粘贴链接 → 点右侧「导入」。',
    width: 1181,          // 原图像素宽
    height: 907,          // 原图像素高
    annotations: [
      { box: [0.0152, 0.2944, 0.2049, 0.3605], text: '左侧菜单点「订阅」。' },
      { box: [0.2269, 0.1345, 0.8340, 0.1797], text: '把订阅链接粘贴到顶部输入框。' },
      { box: [0.8433, 0.1367, 0.9111, 0.1786], text: '点右边的「导入」按钮。' }
    ]
  }
]
```

- `box` 是 `[左, 上, 右, 下]`，全部用 **0~1 的比例**（像素坐标 ÷ 图片宽或高），所以手机、桌面、灯箱缩放都会自动对齐。
- 序号按数组顺序自动编号 ①②③…，不用手写；`text` 会原样显示在图下方的说明列表里，同样支持彩色标记。
- 有 `annotations` 的图片会自动改成**完整显示不裁切**（按 `width/height` 的比例）；没有标注的图片默认按 16:10 裁切展示，也可以单独加 `fit: 'contain'` 让它完整显示。
- 想量坐标：用任意看图软件读出像素位置，再除以图片宽高即可；也可以直接微调 `box` 里的数字，刷新页面看效果。

当前 11 张新增截图与 2 张旧截图的标注要点：

| 图片 | 对应步骤 | 标注数量 | 标注内容 |
| --- | --- | --- | --- |
| `ninjacloud-plan-popup.png` | 第 4 步 图 1 | 4 | 购买套餐 → 用户中心 → 中间下方「订阅」→ 弹窗「复制链接 / 导入 Clash」 |
| `clash-subscribe.png`（复用） | 第 4 步 第 2 张图 | 3 | 左侧订阅 → 粘贴订阅链接 → 点导入 |
| `llmrouter-keys.png` | 第 5 步 图 2 | 2 | 左侧「API 密钥」→ 右上角「创建密钥」 |
| `llmrouter-create-key.png` | 第 5 步 图 3 | 3 | OpenAI 分组 → 推荐 GPT-5xPro【首选】→ 右下角创建 |
| `packycode-models.png` | 第 5 步 图 4 | 3 | OpenAI 筛选 → 可用令牌分组 → 模型价格卡 |
| `chatgpt-login-api.png` | 第 5 步 登录图 | 2 | 「使用其他方式登录 / 换一种方式登录」→ API 密钥登录；黑色「继续登录」供路线 1 / 2 账密登录 |
| `chatgpt-language-zh.png` | 第 5 步 语言图 | 3 | 左侧 General / 常规设置 → 语言 App language 下拉 → 选简体中文 / 中文（中国） |
| `clash-mi-ios.png` | 路线 B 第 1 步 图 1 | 2 | App Store 蓝链（可复制）；部分地区不显示 / 换区自查说明 |
| `ccswitch-desktop-shortcut.png` | 第 6 步 图 7 | 3 | cc-switch.exe → 发送到 → 桌面快捷方式 |
| `ccswitch-codex.png` | 第 6 步 图 5 | 3 | 左侧 Codex → 右上角添加供应商 → 使用中 |
| `ccswitch-add-provider.png` | 第 6 步 图 6 | 5 | 更换 / 自定义 → 名称 → API Key → API 请求地址 → 添加 |
| `llmrouter-endpoints.png` | 第 6 步 图 8 | 3 | 默认端点 / Api2 / Api3 三个 API 端点 |

### 替换背景图

1. 准备一张**浅色二次元插画**（横图更佳，建议宽度 1600–2400px，压缩成 JPG 或 WebP，尽量控制在 500 KB 左右）。
2. 保存为 `assets/bg-dsh.jpg`（或任意文件名，和下一步填的路径一致即可）。
3. `SITE_CONFIG` 里的 `backgroundImage` 当前已指向 `'assets/bg-dsh.jpg'`；换图时改成新文件名即可。
4. 刷新页面即可。背景图固定在底层，上方始终叠着一层浅白半透明遮罩，正文放在高不透明度白底卡片里，不会挡住文字。
5. 窄屏（≤820px）会把背景图定位在靠右下方，保证大肥鱼仍在画面里；换成其他构图时，可调整 `<style>` 里 `@media (max-width: 820px) { .bg-photo { background-position: ... } }` 的百分比。
6. 如果 `backgroundImage` 留空，或填写的图片加载失败，会自动使用页面内置的浅色渐变 + 云朵、星星、花瓣 SVG 插画兜底。
7. 顶部「背景」按钮可以临时显示 / 隐藏背景，选择会记在本机浏览器里（`gptUse.v1.ui`）。访客各自开关，互不影响。

> 当前背景图人物来自网络上的 DSH 大肥鱼（DeepSeek 拟人）同人图，仅作个人教程页装饰；如果要公开发布或商用，建议换成你有权使用的图片（替换方法同上）。

---

## 数据保存说明（localStorage）

本工具只在访客浏览器的 `localStorage` 中写入以下 key，不会把它们发送到任何服务器：

| key | 内容 |
| --- | --- |
| `gptUse.v1.progress` | 上次选择的路线 `lastTrackId`，以及每条路线各自的进度 `tracks[路线id]`：当前解锁到的步骤 `activeStep`、正在查看的步骤 `viewStep`、每个小步的勾选状态 `checks`、已同意使用须知的步骤 `gates`、已主动跳过的可选步骤 `skipped`、是否已完成 `finished`。两条路线分开保存，互不影响。 |
| `gptUse.v1.ui` | 界面偏好，目前只有背景显示 / 隐藏状态 `bgHidden`。 |
| `gptUse.v1.__probe__` | 启动时检测 `localStorage` 是否可用的临时 key，检测完立即删除，不会保留数据。 |

补充说明：

- 刷新页面、关掉浏览器再打开，会回到上次停留的路线和步骤；如果直接打开不带 `#` 的 `index.html`，也会按上次保存的路线和步骤恢复。
- 顶部步骤条只能点回看已完成的步骤或当前步骤，灰色锁的未解锁步骤无法点击；直接改地址栏里的 `#` 去访问未解锁步骤也会被拦截并回到可进行的步骤。
- 回看旧步骤时，复选框已锁定，不会误改进度；已跳过的步骤在回看时也只读。
- 顶部的「重置本路线」和完成页的「重置进度」都会弹出二次确认；确认后**只清空当前路线的进度**（含该路线的使用须知同意记录和已跳过记录），不影响另一条路线，也不会调用 `localStorage.clear()`。
- 如果浏览器处于隐私 / 无痕模式或禁用了本地存储，页面顶部会出现黄色提示条：功能仍可正常使用，但刷新或关闭后不保留进度。
- 想彻底清掉本工具的所有数据：在浏览器开发者工具的 Application → Local Storage 里删除 `gptUse.v1.progress` 和 `gptUse.v1.ui` 即可。

---

## 免费发布到网上（访客无需登录 GitHub）

发布后把生成的网址发给朋友，朋友用手机或电脑浏览器直接打开即可，不需要登录任何账号，也不需要安装任何东西。

### 方式一（首选）：GitHub Pages

适用：长期使用、网址固定、可随时更新。

**首次发布：**

1. 登录 GitHub，点右上角 **+ → New repository**。
2. 填写仓库名，例如 `gpttool` 或 `gpt-use-guide`；可见性选择 **Public**（公开）；其他选项保持默认，点 **Create repository**。
3. 在新建的仓库页面点 **Add file → Upload files**。
4. 把 `gptUse` 文件夹里的 **`index.html`** 和 **`assets` 文件夹**一起拖进上传区。
   - 关键：`index.html` 必须直接位于仓库**根目录**，上传后仓库文件列表里应直接看到 `index.html`；不要多套一层 `gptUse/` 目录。
   - 如果上传整个 `gptUse` 文件夹导致页面路径变成 `gptUse/index.html`，请重新把 `index.html` 和 `assets/` 拖到仓库根目录再提交。
   - `README.md` 不是访客查看网页所必需的，可以一起上传，也可以留在本地。
5. 页面下方填写简短说明，点绿色按钮 **Commit changes** 提交。
6. 打开仓库的 **Settings → Pages**。
7. 在 **Build and deployment** 下：
   - **Source** 选 `Deploy from a branch`；
   - **Branch** 选 `main`，目录选 `/ (root)`；
   - 点 **Save**。
8. 等待 1–2 分钟，刷新 Pages 页面，顶部会出现访问地址：
   `https://<你的GitHub用户名>.github.io/<仓库名>/`
   例如用户名是 `yourname`、仓库名是 `gpttool`，地址就是 `https://yourname.github.io/gpttool/`。
   > 注意：能否用某个短域名或 `gpttool` 前缀，取决于你的 GitHub 用户名和仓库名；GitHub Pages 的默认地址一定是 `https://<用户名>.github.io/<仓库名>/`，不是随便填一个单词就能用。
9. 把该地址发给朋友即可。公开仓库开启 Pages 后，任何人凭网址都能直接访问，**不需要 GitHub 账号，也不需要任何验证**。

**更新内容后重新发布：**

1. 在本地改好 `index.html`（或替换 `assets/` 里的图片）。
2. 打开 GitHub 仓库，点 **Add file → Upload files**，把更新后的 `index.html` 和 `assets/` 重新拖进去覆盖，填写说明后点 **Commit changes**（也可以直接点进文件 → 铅笔图标编辑 → Commit changes）。
3. 等待 1–2 分钟，刷新线上页面即可看到新内容。
4. 如果浏览器或微信内置浏览器仍显示旧缓存，在网址后面临时加上 `?v=日期` 强制刷新，例如：
   `https://<你的GitHub用户名>.github.io/<仓库名>/?v=20261217`
   以后每次大改可以把日期换成当天日期。

**常见问题：**

- 打开是 404：先确认仓库文件列表根目录直接有 `index.html`、分支选的是 `main` 且目录是 `/ (root)`，再等 1–2 分钟刷新。
- 图片不显示：确认 `assets/` 里文件名大小写和 `SITE_CONFIG` 中填的路径完全一致（`bg.jpg` 和 `BG.JPG` 不一样）。
- 改了内容线上没变：确认已经 Commit 成功，并且等待 1–2 分钟后刷新；必要时给网址加 `?v=日期`。
- 电脑关机后打不开本地文件：本地的 `file:///D:/...` 链接只在这台电脑上有用；要电脑关机也能访问，必须发布到 GitHub Pages 或其他静态托管平台。

### 方式二（备选）：Cloudflare Pages

适用：不想用 GitHub，直接拖文件夹上线。访客同样不需要登录。

1. 打开 `https://dash.cloudflare.com/` 并注册 / 登录 Cloudflare 账号（只有发布者需要账号，访客不需要）。
2. 进入左侧 **Workers & Pages（计算 / Workers 和 Pages）**，点 **Create（创建）**，选择 **Pages** 标签页，再选择 **Upload assets（上传资产 / Direct Upload）**。
3. 给项目起一个名字，例如 `gpt-use-guide`，点创建。
4. 把整个 `gptUse` 文件夹（里面根目录直接是 `index.html`、`README.md` 和 `assets/`）拖进上传区，等待上传完成。
   - Cloudflare 控制台界面可能随版本调整，认准「Pages → Upload assets / Direct Upload」即可。
5. 点 **Deploy site（部署站点）**，完成后会得到类似 `https://<项目名>.pages.dev` 的网址。
6. 把 `https://<项目名>.pages.dev` 发给朋友即可直接访问，访客无需登录。
7. **更新：** 回到该 Pages 项目 → **Create new deployment（创建新部署）** → 选择上传 / 直接上传，把更新后的整个文件夹再拖进去，等待部署完成。线上地址不变。

### 方式三（备选）：Netlify Drop

适用：临时快速上线，拖拽即可。访客同样不需要登录。

1. 打开 `https://app.netlify.com/drop`。
2. 把整个 `gptUse` 文件夹拖进页面中央的上传区域（确保文件夹根目录直接有 `index.html` 和 `assets/`）。
3. 等待上传和部署完成，页面会给出一个 `https://<随机名称>.netlify.app` 网址。
4. 把该网址发给朋友即可，访客无需登录。
5. **更新：** 改好本地文件夹后，再次打开 `https://app.netlify.com/drop` 把更新后的 `gptUse` 文件夹拖进去，得到新部署；建议注册 / 登录 Netlify 后认领站点，这样可以在后台长期管理，或给站点改一个更好记的名字。访客访问依然不需要登录。

---

## 交付前自检清单

- [x] 刷新页面能恢复上次的路线、步骤和勾选状态
- [x] 小步没勾完时「下一步」禁用，并提示「还有 N 小步未完成」
- [x] 可以点回看已完成步骤，回看时进度不丢、不会被修改
- [x] 两条路线进度各自独立保存，互不串线
- [x] 360 / 375 手机宽度无横向滚动，步骤条横向滑动
- [x] 触控按钮高度不小于 44px
- [x] 背景层不遮挡正文，所有文字位于高不透明度白色卡片内
- [x] 链接由 `SITE_CONFIG` 生成，配置有效 URL 后在新标签页打开（`target="_blank" rel="noopener"`）
- [x] 缺图或图片加载失败时显示占位，不出现裂图
- [x] 「重置进度」有二次确认，只清空当前路线进度和本工具自己的 key
- [x] localStorage 不可用时降级为不保存并显示提示
- [x] 支持键盘操作：按钮均为 `button` / 链接，焦点可见，图片有 `alt`，弹窗可 Esc 关闭
- [x] 使用须知未同意时下载链接锁定、小步不可勾选；同意按钮 5 秒倒计时后可点
- [x] 同意状态刷新后保留；重置本路线后会重新要求同意
- [x] 截图标注（红框 + 序号）在桌面、手机、灯箱中都与原图元素对齐，图下方有对应文字说明
- [x] 彩色重点文字（`txt-red/blue/orange/green/pink`）在小步、警告、路线卡、图注、灯箱、资源区正常渲染
- [x] 首页固定「资源速查」+ 顶栏「资源」弹窗汇总路线 A 全部 16 个有效链接，逐字匹配，可打开 / 复制；同意第 1 步须知前自动隐藏第 1 步的 4 个下载链接并显示锁定提示
- [x] 第 4 步乞求表情包、两张标注图（含复现 Clash 导入图）、两条专属注册链接、红字警告均正常，无读秒
- [x] 第 5 步三条登录路线卡（代充 / Telegram / API 三家）与图 2–图 4 标注正常；新增登录图（API 密钥登录）与语言图（换中文）及对应小步
- [x] 第 6 步图 7/5/6/8 标注、三个 `/v1` 请求地址（PackyAPI 已换为 `https://www.packyapi.ai/v1`）、`sk-` Key 提示、重启 GPT 生效提醒正常
- [x] 首页 / 完成页固定「联系作者」卡片：微信号 `_gptinstall` 点击复制、备注来意提示、重启 + 挂🪜提醒；完成页体现「正式完成」
- [x] 第 6 步「跳过这一步」二次确认、`skipped` 持久化、完成页 100%、回看只读、重置清空 skipped 均通过
- [x] 全程浏览器 E2E：51 项检查全部通过，无运行时 JS 报错

---

## 完成情况与后续清单

路线 A 的 6 步（下载 Clash Verge → 导入临时订阅 → 开启系统代理 → 注册自己的机场 → 安装 ChatGPT 并登录 → 配置 CC Switch）已按素材全部填好；路线 B 的 4 步（Clash Meta / Clash Mi → 免费订阅 → 自己的机场 → DSH GO）也已补齐真实链接、文案与手机截图。所有配图都已放进 `assets/` 并加好标注，乞求表情包、资源速查、「下载慢通用提示」和「联系作者（微信点击复制、免费发安装包）」也已就位。第 5 步补了 API 密钥登录与换中文教学，第 6 步补了重启 GPT 生效提醒，PackyAPI 请求地址已换为 `https://www.packyapi.ai/v1`。路线 B 第 2 步已补 Clash Meta 创建配置 / 粘贴订阅 URL 两张截图，第 4 步已补 DSH GO 主界面截图；页面正文已无「待补充」占位。

**路线 A（电脑 ChatGPT / Codex）——可选增强**

- [ ] **第 1 步的配图（可选）**：当前用 `hideImages: true` 隐藏了配图区；如果想放下载页 / 网盘页截图，把图片放进 `assets/`，填好 `images` 并删除 `hideImages: true` 即可（`width`、`height`、`annotations` 可选）。
- [ ] **Clash Verge 安装过程截图（可选）**：第 2 步第一个小步是「双击安装包完成安装」，如果想更保姆级，可以补一张安装向导截图。
- [ ] **截图内容随中转站 / 机场改版可能变化**：图 1–图 8 的标注位置按当前提供的截图量取；若之后官网改版，需要重新截图并调整 `annotations[].box`。图中文字（如 LLMRouter 的端点域名、分组名称与倍率）以页面实际显示为准，链接地址以 `SITE_CONFIG` 中用户提供的文案为准。

**路线 B（手机 DSH GO）——4 步已全部补齐**

- [x] 路线简介、4 步标题 / 时长 / 目标 / 小步 / 链接 / 提示 / 完成标准
- [x] 第 1 步 5 秒使用须知 gate（与路线 A 同款）；安卓 F-Droid / 备用 / 网盘 + 苹果 App Store 链接；图 1（iOS 说明）带 ①② 标注
- [x] 第 2 步复用临时免费订阅；第 3 步复用机场专属 / 备用链接 + 机场弹窗标注图 + 乞求表情包；第 4 步官网 + 三平台直链、签名自查 B 站、无需🪜、合理授权提醒
- [x] 第 2 步：`assets/clash-meta-create-config.jpg`、`assets/clash-meta-url.jpg` 两张手机截图 + 3 处红框标注
- [x] 第 4 步：`assets/dshgo-home.jpg` DSH GO 主界面截图 + 2 处红框标注

**通用**

- [x] **背景图**：已放入 `assets/bg-dsh.jpg`（1920×1080，浅色渐变 + 云朵星星 + DSH 大肥鱼人物），`SITE_CONFIG.backgroundImage` 已指向它；想换图按「替换背景图」一节操作。
- [ ] **首页文案**：`title` 目前是「分步安装引导」，`subtitle` 是一句通用说明，可按需要改写。
- [ ] **临时订阅链接更新**：临时订阅失效后，改 `tracks[0].steps[1].links[0].url` 即可，页面其他地方和资源速查会自动同步。
- [ ] **推广 / 专属链接更换**：以后换机场或中转站专属链接，直接改对应 `links[].url` 或 `paths.items[].links[].url`，首页资源区与弹窗会自动更新。
- [x] **发布上线**：已发布到 GitHub Pages（仓库 `interested3041/gpt-install-guide`，公网地址 `https://interested3041.github.io/gpt-install-guide/`），电脑关机后也能访问。

后续改完页面内容后，把 `index.html` 和 `assets/` 提交并推送到 GitHub 仓库的 `main` 分支，等待 1–2 分钟 Pages 自动更新即可。