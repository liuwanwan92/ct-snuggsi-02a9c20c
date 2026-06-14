# 计划：为 snuggsi 编写浏览器端接入/迁移文档，并修复示例页文档缺口

## 背景

snuggsi 是一个 ~1kB 的轻量级 Web Components 库，主打"零构建工具、纯 HTML 即可用"。但仓库内存在 **11 种不同的脚本加载方式**、已废弃的 polyfill、失效的外部链接、以及相互冲突的说明文档，导致新用户在浏览器端接入时无所适从。

**目标**：
1. 新增一份面向前端使用者的接入/迁移文档，统一讲清楚所有真实可用的接入方式
2. 修补示例页和测试中暴露的说明缺口，使文档与实际行为对齐

---

## 产出物

### 1. 主文档：`docs/BROWSER-INTEGRATION.md`

中文撰写，代码示例保持英文。共 12 个章节 + 3 个附录：

| 章节 | 内容 |
|------|------|
| **§0 TL;DR 快速开始** | 推荐写法（module/nomodule CDN 模式）、最小可验证示例、"不要这样做"速查表 |
| **§1 全部接入方式（9种，A-I）** | 按4个等级分类：✅推荐 / ⚠️可用 / 🟡废弃但兼容 / ❌禁止使用。每种给出代码、属性表、来源文件、风险评估 |
| **§2 决策流程图** | ASCII 流程图 + 6行决策表（"我在做 X → 用 Y"） |
| **§3 冲突说明的判别规则** | 6级优先级金字塔：package.json exports > 主 README > dist/README > 子目录 README > 示例代码 > .github/CONTRIBUTING.md |
| **§4 向后兼容性** | 两张表：还能用的旧写法 vs 已经坏掉的旧写法；CalVer 版本说明 |
| **§5 可复现的验证步骤** | 4个完整可运行的 HTML 测试页——module/nomodule 成功、CDN 简写成功、HTTP 协议失败、polyfill 无需证明 |
| **§6 示例文件交叉索引** | 每个示例文件按加载方式分类，标注"值得参考"等级 |
| **§7 已知问题清单** | 15项问题：严重缺陷(D1-D5)、文档缺失(G1-G5)、冲突(C1-C4)、测试框架碎片化 |
| **附录 A** | `dist/` 目录完整文件清单（类型、大小、描述、是否发布到 npm） |
| **附录 B** | `package.json` 入口点完整映射 + 4 种解析场景 |
| **附录 C** | 修补计划：15 个现有文件的逐文件修复清单 + 5 个新文件 + 标准模板 `_TEMPLATE.html` |

### 2. 示例文件修复

以下是对现有文件的具体修改（文档附录 C 的执行部分）：

#### 修复脚本加载方式（15 个文件）

| 文件 | 当前写法 | 修改为 |
|------|----------|--------|
| `examples/hello-world/index.html` | `<script src=/>` | `<script src=https://unpkg.com/snuggsi></script>` |
| `examples/header-group/example.html` | `<script src=/>` | 同上 |
| `examples/github-ribbon/example.html` | `<script src=/>` | 同上 |
| `examples/autocomplete.html` | `<script src=/>` | 同上 |
| `examples/filter.html` | `<script src=/>` | 同上 |
| `examples/x-flashy.html` | `<script src=/>` | 同上 |
| `examples/ie.html` | `<script src=/>` | 同上 |
| `examples/nav-view/example.html` | `<script src=/>` | 同上 |
| `examples/party-line.html` | `<script src=/>` | 同上 |
| `examples/weather-viewer/index.html` | `<script src=/>` | 同上 |
| `examples/user-list/index.html` | `<script src=/>` | 同上 |
| `custom-element-registry/index.html` | `http://unpkg.com/snuggsi` | `https://unpkg.com/snuggsi` |
| `examples/add-subtract/index.html` | `../../dist/snuggsi.js` | 添加注释说明本地开发 vs CDN 用法 |

#### 移除已废弃 polyfill（10 个文件）

从以下文件中移除 `webcomponentsjs/1.0.0/webcomponents-hi-ce.js` 引用：
- `examples/to-do/index.html`, `examples/datalist-/index.html`, `examples/multiple-choice/index.html`
- `examples/party-line.html`, `examples/input-output.html`, `examples/file-upload/test.html`
- `examples/nav-view/example.html`, `examples/weather-viewer/index.html`, `examples/options-scanner.html`
- `event-target/index.html`

#### 替换已失效 URL（8+ 个文件）

将 `devpunks.herokuapp.com` 替换为本地路径 `/typography.css` 或移除：
- `examples/to-do/index.html`, `examples/infinity-calendar/index.html`, `examples/nav-view/index.html`
- `examples/datalist-/index.html`, `examples/weather-viewer/index.html`, `examples/input-output.html`
- `examples/multiple-choice/index.html`, `examples/party-line.html`, `examples/options-scanner.html`

#### 移除 HTML Imports（6 个文件）

移除 `<link rel=import>` 并添加注释说明此 API 已废弃：
- `examples/input-output.html`, `examples/party-line.html`, `examples/nav-view/example.html`
- `examples/datalist-/index.html`, `examples/multiple-choice/index.html`, `examples/file-upload/test.html`

#### 新增文件

| 文件 | 用途 |
|------|------|
| `docs/BROWSER-INTEGRATION.md` | 主文档 |
| `examples/_TEMPLATE.html` | 标准示例模板，使用推荐的 module/nomodule 加载方式 |
| `CHANGELOG.md` | 初始变更日志（从 git tag 和 CalVer 策略反推） |

---

## 关键设计决策

1. **以 `options-scanner.html` 为唯一标杆示例** — 这是整个仓库中唯一使用现代 module/nomodule 模式的示例文件
2. **明确标注 npm 发布缺口** — `"files": ["/dist/*.min*"]` 意味着非压缩版 `snuggsi.es` 和 `snuggsi.js` 不会发布到 npm，但 `options-scanner.html` 通过 unpkg 引用了它们
3. **双重定位** — 文档既可作快速参考（跳 §0 或 §2），也可作深度阅读（读 §1 和 §7）
4. **每种加载方式统一格式** — 代码 → 属性表 → 发现位置 → 风险评估

---

## 验证方法

### 文档本身的验证
- 文档中每个代码片段都应可以在独立 HTML 文件中直接运行
- §5 提供的 4 个验证 HTML 页面应在现代浏览器中产生预期的成功/失败结果

### 示例修复的验证
- 每个被修复的示例文件应在 `npx serve .` 或类似静态服务器下正确加载
- 修复后不应引入新的外部依赖

---

## 执行步骤

1. 创建 `docs/` 目录
2. 编写 `docs/BROWSER-INTEGRATION.md` 主文档（全 12 章 + 3 附录）
3. 创建 `examples/_TEMPLATE.html` 标准模板
4. 逐文件修复 15 个示例文件的脚本加载方式
5. 逐文件移除 10 个文件中的废弃 polyfill
6. 逐文件替换 8+ 个文件中的失效 URL
7. 逐文件移除 6 个文件中的 HTML Imports
8. 创建 `CHANGELOG.md` 初始文件
