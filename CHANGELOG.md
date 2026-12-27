# dsh-skills-manager-plus

[English](README.en.md) | [中文](README.md) | [更新日志]

## 0.2.5 — 2026-12-28

- **适配 DeepSeek Harness 0.4.0-rc.1**：0.4.0 把工作区的目录从 `Workspace.path` 移到了工作区默认环境上（`ctx.workspaceRegistry.environments.mainDirectory(workspace.defaultEnvironmentId)`），旧的 `path` 字段已不存在。本插件此前只读取 `workspace.path` 来列出「项目」作用域，在 0.4.0 下项目列表会为空，项目级技能无法查看或保存。现在同时兼容两种结构：有 `path` 时按旧结构读取（0.3.x），没有时通过环境存储解析主目录（0.4.x），项目级技能的查看、添加、编辑、删除与压缩包安装恢复可用。
- 版本要求仍为 `> 0.2.0`：DSH 的版本判定带 `includePrerelease`，该区间接受 0.2.x 稳定版与 0.3.x、0.4.x（含 0.4.0-rc.1）；两份 README 已补充 0.4.x 的兼容说明。
- 核对 0.3.0-rc.2 → 0.4.0-rc.1 的升级指南后，本插件用到的其余契约未变：`webServer.register({ kind, path, handler })`、`ctx.commands.register()` 的定义形状、`agent.followup`、`settings.section` 与 `settings.section.icon` 插槽、`locale.getLocale()` 的 `active` 快照字段、技能 frontmatter 的 `disable-model-invocation` / `user-invocable` 与 `.dsh/skills`、`.agents/skills` 根目录。
- 新增 2 项回归测试（计 102 项）：DSH 0.4 环境结构下的项目根解析，以及旧 `Workspace.path` 结构仍可用。

## 0.2.4 — 2026-12-16

- **修复子路径部署下设置接口 401**（感谢 [@mill413](https://github.com/mill413) 的 [PR #2](https://github.com/appthin/dsh-skills-manager-plus/pull/2)）：DSH 可被反向代理挂在子路径（如 `/dsh/`）下，而客户端此前用根绝对 URL `/skills-manager-plus/...` 请求宿主接口，请求会越过挂载点、丢掉会话 cookie，接口返回 401，页面因此空白。现在改为以 `document.baseURI` 解析接口地址，根部署与子路径部署均可用。
- **版本要求改为 `> 0.2.0`**：不再宣称支持 0.1.x。`engines.dsh` 与两份 README 同步为该区间；DSH 的版本判定带 `includePrerelease`，故此区间接受 0.2.x 稳定版与 0.3.x（含 0.3.0-rc.2）。
- 兼容性核查：在 DeepSeek Harness **0.3.0-rc.2** 上完成逐项契约核对与线上实测，**无需适配改动即可正常加载运行**。核对结论：
  - 宿主端 `webServer` / `commands` / `workspaceRegistry` 三个契约均未变：`webServer.register({ kind, path, handler })` 仍可用（`auth` 默认 `required`，本插件的接口因此需要浏览器登录凭据，属预期行为）；`ctx.commands.register()` 的 `definitionId` / `recordInput` / `handler` 定义形状未变；`ctx.workspaceRegistry.list()` 仍返回带 `path` 的工作区列表。
  - 客户端端 `settings.section` 与 `settings.section.icon` 两个插槽的注册形状未变，导航图标仍走宿主自己的图标席位。
  - `locale.getLocale()` 快照字段仍是 `active`，「语言跟随」逻辑不受影响。
- 100 项回归测试全部通过。

## 0.2.3 — 2026-11-08

- 适配宿主新的设置导航图标插槽 `settings.section.icon`：更新后的外壳把导航图标收进自己的 `span.navIcon`，旧的 `button[data-skillsmp-nav]>svg:first-child` 选择器再也匹配不到兜底齿轮，于是「技能与命令」一行同时出现宿主兜底齿轮与本插件自绘四角星。现在本插件把四角星注册进该插槽（按 section id `skills` 匹配），外壳直接渲染它、不再画兜底字形——自绘图标保留，重复的齿轮消失。
- 旧外壳（未声明该插槽）保持原方案：标记导航行 + `::before` 遮罩自绘字形，行为不变。插槽一旦生效，标记逻辑立即停用并清掉已有标记，避免一行两个字形。
- 新增 3 项回归测试（计 100 项）：插槽注册与字形形状、旧外壳仍标记行、插槽生效时不再标记行。

## 0.2.2 — 2026-10-10

- 修复「深色主题下主按钮文字看不清」：`--dsw-alias-brand-primary` 是**随主题反转**的强调色（浅色主题 #0f1115 近黑，深色主题 #f9fafb 近白），而主按钮此前写死 `color:#fff`——浅色下白字黑底正常，深色下就变成白字白底（对比度 **1.05:1**，几乎不可见）。受影响的是「添加技能」「添加命令」以及各弹窗的「确认」按钮。现改为取同样反转的应用表面色，两个主题下分别为 18.90:1 与 17.45:1。
- 修复弹窗在深色主题下的可读性：弹窗面此前用 `--dsw-alias-bg-overlay`，该 token 在深色主题下是**中灰 #61666b**，导致说明文字（3.85:1）与状态标题（1.76–2.70:1）对比度不足；改用宿主面板自身使用的 `--dsw-alias-bg-layer-2`，深色下全部提升到 4.2:1 以上。
- 遮罩改用宿主的主题感知 token `--dsw-alias-bg-mask-1`（浅色 24% 黑、深色 50% 黑）。此前写死 `rgba(0,0,0,.32)`，在深色主题下几乎看不出遮罩。
- 修复「安装结果」标题：状态色本身两个主题取值固定，作为**文字**压在弹窗面上时深色只有 1.76–2.55:1。现改为标题用常规文字色（深色 13.34:1），状态色只落在图标上——状态仍由图标形状与颜色表达。
- 修复开关滑块：轨道关闭态此前误用发丝级边框 token `border-l2` 当填充（浅色 1.2:1、深色 1.5:1，几乎看不出轨道），滑块又写死 `#fff`（深色下压近白轨道仅 1.0–1.5:1）。现轨道关闭态用中性 `label-secondary`、开启态仍用绿色 `state-success-primary`、滑块用随主题反转的 `bg-base`，并加一层投影定义边缘：滑块对轨道深色 **12.11:1 / 8.00:1**、浅色 5.80:1 / 2.28:1。附带说明：设计系统自带的 `switch-thumb` 不能用于此——它在深色是 #adb2b8，压固定绿轨道只有 **1.07:1**。
- 新增 5 项回归测试（共 97 项），把上述不变量固化成断言。

**已知未改（浅色主题，非本次范围）：** 警告文字用的琥珀色 `state-warn-primary`（#f59e0b）在浅色下对白底只有 2.15:1，偏浅；这是宿主调色板本身的取值，换成 `state-warn-label`（#dd8629）也只能到约 2.6:1。深色主题下该色为 6.49–7.31:1，正常。

## 0.2.1 — 2026-09-29

- 兼容性核查：在 DeepSeek Harness **0.2.0-rc.2** 上完成逐项契约核对与线上实测，无需适配改动即可正常工作（宿主的 `webServer` / `commands` / `workspaceRegistry` / 技能 frontmatter 契约与技能根目录在 0.1.6-alpha.1 → 0.2.0-rc.2 之间均未变化）。
- 修复「语言跟随」失效：`locale.getLocale()` 返回的快照字段是 `active`，此前误读为 `id`，导致**英文界面下本页仍显示中文**（该缺陷自 0.1.6 起就存在）。现在按 `active` 判定，并支持 `en-US` 这类区域标签。
- 语言快照结构无法识别时改为回退到浏览器语言，而不再默默锁定中文。
- 新增 4 项回归测试覆盖上述行为（共 92 项）。

## 0.2.0 — 2026-09-22

- 从压缩包安装技能：支持 zip / tar / tar.gz，自动识别常见技能包布局（GitHub「Download ZIP」包裹目录、skillhub 的根 `SKILL.md` 整包、嵌套包装目录），deflate(method 8) 压缩也能正确解出；安装后弹出结果窗，区分「成功 / 部分成功 / 没有可安装技能 / 失败」，列出已安装与跳过清单。
- 安装更稳：跳过提示只报告**能解析出 frontmatter** 的技能候选——包装目录里的 `README.md`、`LICENSE.md` 等无 frontmatter 文件不再被误报为「跳过技能」。
- 删除改用插件自己的确认弹窗（不再用浏览器原生 `window.confirm`），危险操作红色高亮、防重复点击。
- 修复「项目级技能删除失败」：换用 rename→rm + 存在性校验 + PowerShell 回退，彻底清掉 `.deleting` 暂存目录。
- 修复「选中某个项目后页面空白」：扫描跳过隐藏目录、无 `SKILL.md` 目录给出具体名字、前端对空名字兜底。
- 添加 / 从压缩包安装技能时，「保存位置」默认选中页面当前已选的项目。
- 修复「保存位置」下拉看起来重复（项目同名时用父目录限定标签，根目录去重）。

## 0.1.1 — 2026-09-19

- 文档修正：英文版 README 与 CHANGELOG 顶部的「中文」切换链接已指向中文 README。

## 0.1.0 — 2026-09-19

- 首个版本。在 DeepSeek Harness 设置界面的左侧边栏新增「技能与命令」页面：
  - 技能：查看、展开预览、启用/停用、编辑、删除与添加，支持「全局 / 项目」作用域、搜索与分页。
  - 命令：把常用提示词保存为 `/命令`，输入 `/` 选中后即以用户消息发送给模型。
  - 导入设置：一键启用 / 停用 `.agents` 技能目录（用户级与项目级），只还原本页停用的技能。
  - 多语言：中文 / English，跟随界面并可手动切换。
- 宿主端：loopback HTTP API、技能 / 命令文件读写、状态文件、命令文件监视与注册。
- 测试：31 项，覆盖技能与命令存储、宿主 API 与客户端 bundle 加载。