# [FEATURE] 兼容手机与电脑屏幕分辨率

- 编号: 001
- 状态: open
- 提出日期: 2026-10-07
- 优先级: P1
- 关联: 无

## 背景与动机

`nav_web.py` 的实际部署环境有两类：Termux（Android 手机，竖屏约 360px 宽）与桌面浏览器（约 1440px 宽）。项目目前只做到「不崩坏」，两端都没有被认真适配：

- 手机上站点名称被截断到只剩约 5 个汉字，`.card-name` / `.card-desc` 的 `text-overflow: ellipsis` 把信息吃掉大半。
- 弹窗高度用 `85vh`，手机浏览器地址栏收起/展开时高度跟着跳变，同一次操作中弹窗尺寸不稳定。
- iOS Safari 会按 980px 基准放大 14px 正文，字号在手机上偏大，横屏尤其明显。
- 桌面端 1440px 宽时 `.wrap` 上限 72rem（1152px）导致左右各留 144px 空白，而 1024–1152px 这一段网格列宽几乎没有变化，宽屏收益拿不到。
- 刘海屏与底部手势条区域没有 `env(safe-area-inset-*)` 处理，header 与编辑按钮会被系统 UI 压住。

本项目与 React 版（`/root/tools/nav`，端口 18080）保持功能一致，布局策略也应一并对齐，见「与 React 版的关系」。

## 目标

1. 手机竖屏（320–430px）下站点名称与描述完整可读，不出现无意义的截断。
2. 手机横屏、平板、桌面各档位下网格列数与内容宽度合理，无过度空白。
3. 弹窗在手机浏览器地址栏状态变化时高度稳定。
4. iOS Safari 正文不被人为放大，视觉字号与安卓一致。
5. 刘海屏 / 底部手势条区域不遮挡 header 与编辑按钮。
6. 触屏与鼠标两种输入设备下操作条各自可用（现状已实现，保持）。

## 方案

改动集中在 `static/app.css` 与 `static/index.html`，不涉及 `nav_web.py` 与 `app.js` 的逻辑。响应式完全由 CSS 承担，`app.js` 目前除 `prefers-color-scheme` 外无任何尺寸相关代码（`app.js:186` 的 `matchMedia`），本issue 不引入 JS 尺寸监听。

### 1. 正文字号与文本缩放（`app.css:31-39`）

给 `html` 加 `-webkit-text-size-adjust: 100%; text-size-adjust: 100%`，让 iOS Safari 按真实 CSS 像素渲染 14px，不做放大。

### 2. 内容宽度上限（`app.css:57`）

`max-width: 72rem`（1152px）上调，使 4 列断点的收益区间完整覆盖到常见桌面宽度，同时避免超宽屏上行长过长。取值与网格断点（`app.css:111-114`，1024px 起 4 列）配套：内容区上限设为略高于 4 列在 1440px 视口下的舒适列宽，减少 1024–1152px 区间内「列数没变、列宽也不变」的收益损失。

具体取值在实现时按1440px 视口实测卡片列宽确定，要求卡片名称有足够空间显示完整中文站点名。

### 3. 网格断点清理与窄屏单列（`app.css:111-114`）

- 删除 `min-width: 640px` 那条里重复的 `grid-template-columns: repeat(2, 1fr)`（与基础规则同值，被覆盖，无作用），只保留该行的 `gap` 调整。
- 在基础规则之前增加窄屏单列规则：视口小于 360px 时 `.grid` 改为 1 列，让名称有整行宽度可用。320px 是当前主流设备的最小宽度，必须能正常显示。

### 4. 卡片文本截断（`app.css:133-135`）

现状下 `.card-text` 有 `padding-right: 16px` 给 `.ping` 让位，`.card-name` 实际可用宽度在 360px 视口 2 列时仅约 80px（已扣除 wrap padding 32px、grid gap 8px、card padding 20px、card 边框 2px、icon-box 32px、inner gap 10px、ping 让位 16px），14px 中文只能放约 5 个汉字。

改法：允许名称在窄屏换行显示两行（`-webkit-line-clamp` 或 `white-space: normal` + 行数限制），描述保持单行省略；或减小 `.card-text` 的 `padding-right` 与图标占位，让名称获得更多宽度。具体取值在实现时于 360px 实测确定。

### 5. 弹窗高度稳定（`app.css:167`）

`max-height: 85vh` 改为 `dvh`（动态视口高度），并保留 `vh` 作为不支持 `dvh` 的旧浏览器回退值。同时把 `viewport-fit=cover` 加入 `index.html:5` 的 viewport meta，让 `env(safe-area-inset-*)` 生效。

需要注意：`max-height` 同时约束了弹窗高度，而 `modal-mask`（`app.css:160`）已有 `padding: 16px`，改成 `dvh` 后要确认长表单（站点编辑、反馈跟进）在手机地址栏展开时仍能滚动到底部。

### 6. 安全区（`app.css:60-65` `header`、`app.css:97` `main`）

header 的 `padding-top` 与 main 的上下padding 叠加 `env(safe-area-inset-top/bottom)`，刘海屏与底部手势条区域不被压住。仅在 inset 值为 0 时无额外开销。

### 7. 编辑操作条（`app.css:141-156`）

现状用 `@media (hover: hover) and (pointer: fine)` 区分触屏与鼠标：触屏常显在卡片底部，鼠标设备悬浮右上角。这个设计是对的，本 issue 保持不变，只在第 4 项调整卡片内部布局时确认两者不冲突。

## 调研：开源框架的多平台适配做法

调研 Tailwind CSS、Bootstrap、Material UI 与 MDN 的实现方式，通用做法集中在以下方面：

- 断点采用移动优先（mobile-first）：基础样式服务窄屏，使用 `min-width` 媒体查询逐级增加列数与间距。Tailwind 默认断点为 40 / 48 / 64 / 80 / 96rem，Bootstrap 6 默认断点为 576 / 768 / 1024 / 1280 / 1536px，Material UI 默认断点为 0 / 600 / 900 / 1200 / 1536px。断点值集中在框架主题中配置，页面只按档位覆盖。
- 输入设备能力通过 CSS 媒体查询区分。Tailwind 的 `hover` 状态包裹在 `@media (hover: hover)` 中，`pointer-coarse` 变体对应 `@media (pointer: coarse)`，用于触屏设备加大点击区域与间距；`pointer-fine` 对应鼠标、触控板等精确指针设备。触屏控件需要 44px 以上的点击高度，表单控件在 iOS Safari 中使用 16px 字号，避免聚焦时触发页面自动放大。
- 容器内部适配使用 container queries。Bootstrap 6 将 navbar、card、list group 等组件的展开与横向排列改为 `@container` 查询，组件根据父容器宽度变化，减少对视图宽度的依赖。
- 移动浏览器地址栏会动态展开与收起，`vh` 不会随浏览器界面变化，弹窗使用 `dvh` 跟随当前可见视口，同时保留 `vh` 作为旧浏览器回退。
- iOS 刘海屏与底部手势条通过 `viewport-fit=cover` 开启全屏布局，再使用 `env(safe-area-inset-top/right/bottom/left, 0px)` 逐边保留安全空间，确保 header、正文与弹窗内容不被系统界面遮挡。
- 文本使用 `-webkit-text-size-adjust: 100%; text-size-adjust: 100%` 保持 CSS 像素字号，避免 iOS Safari 按虚拟视口放大正文。

### 在 nav-py 中的对应处理

- `static/index.html:5` 的 viewport meta 增加 `viewport-fit=cover`。
- `static/app.css` 使用 360 / 640 / 768 / 1024px 移动优先断点，基础网格为 1 列，`.wrap` 上限为 80rem。
- `static/app.css` 将鼠标悬停样式限制在 `@media (hover: hover) and (pointer: fine)`；触屏设备通过 `@media (pointer: coarse)` 设置按钮 `min-height: 44px` 与表单控件 `font-size: 16px`。
- `static/app.css` 弹窗使用 `max-height: 85dvh` 并保留 `85vh` 回退；`.wrap`、`header`、`main`、`.modal-mask` 使用 `env(safe-area-inset-*, 0px)`。
- 卡片名称在窄屏下最多显示两行，描述保持单行省略。
- 容器查询暂未引入：页面只有单层 `.wrap` 容器，网格列数随视图宽度变化即可满足需求，组件没有在侧栏等不同宽度容器中复用的场景。

参考来源：

- Tailwind CSS Responsive design: https://tailwindcss.com/docs/responsive-design
- Tailwind CSS Hover, focus, and other states: https://tailwindcss.com/docs/hover-focus-and-other-states
- Bootstrap Breakpoints: https://getbootstrap.com/docs/6.0/layout/breakpoints/
- Material UI Breakpoints: https://mui.com/material-ui/customization/breakpoints/
- MDN `<meta name="viewport">`: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport
- MDN `env()`: https://developer.mozilla.org/en-US/docs/Web/CSS/env

## 验收标准

- [ ] 320px 视口下网格为 1 列，站点名称完整显示
- [ ] 360px 视口下站点名称可读（不少于 8 个汉字，或换行两行完整显示）
- [ ] 768px / 1024px / 1440px 各档位下网格列数与内容宽度合理，1440px 下无过大左右空白
- [ ] 手机浏览器地址栏收起/展开时，弹窗高度不跳变
- [ ] iOS Safari 中正文 14px 不被放大
- [ ] 刘海屏机型上 header 标题与底部编辑按钮不被系统 UI 遮挡
- [ ] 触屏设备上卡片编辑操作条常显可点，鼠标设备上悬浮显示，两种输入均可用
- [ ] 电脑端视觉与改动前无明显回退
- [ ] 明暗双主题在两种屏幕上均正常

## 影响面

仅前端静态资源：`static/app.css` 与 `static/index.html`。不触碰 `nav_web.py`、`static/app.js` 逻辑，不涉及 `config.json` 结构、API 与写入路径。

`static/` 下的文件由后端直接从磁盘提供（`nav_web.py` 的 `/static/` 路由），改完刷新浏览器即生效，不需要重启服务、无需重新构建。

## 与 React 版的关系

React 版（`/root/tools/nav`）用 Tailwind，响应式写在组件 class 里（`src/components/GroupSection.tsx:45` 的 `grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4`）。本 issue 的第 3 项指出 nav-py 存在「640px 断点重复声明列数」的问题，React 版 `grid-cols-2 sm:grid-cols-2` 是同一处重复，两边应对齐处理。nav-py 的内容宽度上限已调整为 80rem（对应 Tailwind `max-w-7xl`），React 版同步时 `max-w-6xl` 也应调整为 `max-w-7xl`，列数阶梯（2 → 3 → 4）与输入设备适配策略保持一致，避免两个版本在同一屏幕下表现不同。

## 说明

- 本 issue 的第 4 项与第 2 项都涉及具体像素取值，取值在实现时按实测确定后再回填本文件，不在计划阶段锁定。
- iOS 设备无法在本机（Termux Android）实测，`text-size-adjust` 与 `dvh` 的效果需要在真机上人工确认；无法验证的部分在「验证」小节写明。
- `static/app.css` 与 `static/index.html` 已完成修改，等待多尺寸浏览器与 iOS 真机验证；验证通过后再更新验收项与状态。