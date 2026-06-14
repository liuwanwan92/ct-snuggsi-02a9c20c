# snuggsi ツ — 浏览器集成完全指南 / Browser Integration Guide

> **本文档是 snuggsi 库在浏览器中加载、集成与使用的唯一权威指南。**
> 仓库内散布着 11 种以上互相矛盾的 `<script>` 加载方式、已废弃的 polyfill、已下线的 Heroku URL,
> 以及空白的 README 文件。本文档旨在为使用者厘清一切，提供一条明确的前进路径。

---

## 目录 / Table of Contents

- [0. TL;DR — 三分钟快速上手](#0-tldr--三分钟快速上手)
- [1. 当前可用的全部集成方式](#1-当前可用的全部集成方式)
- [2. 选择决策流程图](#2-选择决策流程图--decision-flowchart)
- [3. 文档冲突解决优先级规则](#3-文档冲突解决优先级规则)
- [4. 向后兼容说明](#4-向后兼容说明)
- [5. 可复现验证步骤](#5-可复现验证步骤)
- [6. 参考示例文件交叉引用](#6-参考示例文件交叉引用)
- [7. 已知文档缺陷与错误清单](#7-已知文档缺陷与错误清单)
- [附录 A: dist/ 文件清单与用途](#附录-a-dist-文件清单与用途)
- [附录 B: package.json 入口点详解](#附录-b-packagejson-入口点详解)
- [附录 C: 建议对现有示例文件的补充修改](#附录-c-建议对现有示例文件的补充修改)

---

## 0. TL;DR — 三分钟快速上手

### 最简单的方式：一个 `<script>` 标签

```html
<!-- 推荐：一行搞定，适合大多数场景 -->
<script src=https://unpkg.com/snuggsi></script>
```

如果你需要兼容旧浏览器（IE11 等），使用 `module/nomodule` 模式：

```html
<!-- 进阶：现代浏览器加载 ES module，旧浏览器回退 ES5 -->
<script type=module src=https://unpkg.com/snuggsi/dist/snuggsi.min.es></script>
<script nomodule src=https://unpkg.com/snuggsi/dist/snuggsi.min.js></script>
```

> ⚠️ **重要**：不要使用 `//unpkg.com/snuggsi/snuggsi.es` 路径——`snuggsi.es`（非压缩版）**不在 npm 发布列表中**
> （`"files": ["/dist/*.min*"]`）。只有通过 `dist/` 路径引用的压缩版才能通过 npm/unpkg 获取。

### 验证是否生效

```html
<!doctype html>
<title>snuggsi 验证</title>
<script src=https://unpkg.com/snuggsi></script>

<hello-world>
  Hello, {name}!
</hello-world>

<script>
// 使用 snuggsi 的 Element 函数（而非原生 customElements.define）
Element `hello-world`
(class extends HTMLElement {
  get name () { return 'snuggsi 🌎' }
})
</script>
```

打开浏览器，看到 "Hello, snuggsi 🌎!" 即表示集成成功。

### 不要做的事

| 不要做 | 原因 |
|--------|------|
| 使用 `http://unpkg.com/snuggsi` | HTTP 不安全，现代浏览器会阻止混合内容 |
| 引入 `webcomponentsjs/1.0.0` polyfill | HTML Imports 于 2019 年已废弃 |
| 使用 `<script src=/>` | 仅在 `snuggsi serve` 开发服务器下有效 |
| 使用 `https://devpunks.herokuapp.com` | Heroku 免费层已于 2022 年 11 月关闭 |
| 使用 `<link rel=import>` | HTML Imports 规范已从所有浏览器移除 |

---
## 1. 当前可用的全部集成方式

### 1.1 推荐方式 (Recommended)

#### 方式 A: module/nomodule CDN（最佳兼容性）

> **参考文件:** `examples/options-scanner.html`（仓库中唯一正确使用此模式的示例）

```html
<script type=module src=https://unpkg.com/snuggsi/dist/snuggsi.min.es></script>
<script nomodule src=https://unpkg.com/snuggsi/dist/snuggsi.min.js></script>
```

> ⚠️ **路径注意**：仓库示例 `options-scanner.html` 中使用的是 `//unpkg.com/snuggsi/snuggsi.es`（非压缩版），
> 但 `snuggsi.es` **不在** npm 发布列表中（`"files": ["/dist/*.min*"]`）。
> 只有通过 `dist/snuggsi.min.es` 路径才能从 unpkg 正确获取。
> 如果你克隆了完整仓库并用本地服务器运行，则 `snuggsi.es` 可用。

| 属性 | 说明 |
|------|------|
| **工作原理** | 现代浏览器加载 ES module 版本（`snuggsi.es`），旧浏览器回退到 ES5 版本（`snuggsi.js`） |
| **浏览器支持** | Chrome 61+, Firefox 60+, Safari 11+, Edge 16+；IE11 通过 nomodule 回退 |
| **文件大小** | ES module: ~3.9kB min, ES5: ~4.4kB min (Brotli ~1.4kB / ~1.7kB) |
| **适用场景** | 所有生产环境、面向公众的网站 |
| **协议说明** | `//unpkg.com` 协议相对 URL 会自动继承当前页面的 `https:` 或 `http:` |

> **性能提示:** unpkg CDN 会根据请求的 `Accept-Encoding` 头自动返回 Brotli/gzip 压缩版本。
> `package.json` 的 `"unpkg"` 字段指向 `./dist/snuggsi.min.es.js`，因此 unpkg 在无指定路径时
> 也会返回 minified ES module 版本。

#### 方式 B: npm 安装 + 打包工具

```bash
npm install snuggsi
```

```javascript
// ES module import (Webpack / Rollup / Vite / esbuild)
import 'snuggsi'

// 或直接引用 dist 文件
import 'snuggsi/dist/snuggsi.min.es'
```

| 属性 | 说明 |
|------|------|
| **工作原理** | 打包工具读取 `package.json` 的 `"module"` 字段 -> `./dist/snuggsi.min.es` |
| **适用场景** | 已使用构建工具的项目 |

#### 方式 C: npm 安装 + 直接引用 dist

```html
<!-- 安装后直接引用 node_modules 中的文件 -->
<script src=node_modules/snuggsi/dist/snuggsi.min.es></script>
```

| 属性 | 说明 |
|------|------|
| **适用场景** | 不使用打包工具但希望通过 npm 管理版本 |

---

### 1.2 可接受方式 (Acceptable)

#### 方式 D: 简写 CDN（README 推荐）

> **参考文件:** `index.html`, `README.md`

```html
<script src=https://unpkg.com/snuggsi></script>
```

| 属性 | 说明 |
|------|------|
| **工作原理** | unpkg 读取 `package.json` 的 `"unpkg"` 字段，返回 `./dist/snuggsi.min.es.js` |
| **限制** | 作为普通 script 加载，非 ES module；现代浏览器会执行代码但无 module 语义 |
| **适用场景** | 快速原型、CodePen/JSFiddle 演示 |

#### 方式 E: 本地 dist 相对路径

> **参考文件:** `examples/add-subtract/index.html`

```html
<script src=../../dist/snuggsi.js></script>
```

| 属性 | 说明 |
|------|------|
| **工作原理** | 直接引用仓库内 `dist/` 下的编译文件 |
| **限制** | 仅在仓库内开发时有效，部署时需调整路径 |
| **适用场景** | 仓库内部开发/调试 |

#### 方式 F: 本地 dist 绝对路径

> **参考文件:** `examples/infinity-calendar/index.html`（使用 `/dist/snuggsi.js` 模式）

```html
<script src=/dist/snuggsi.js></script>
```

| 属性 | 说明 |
|------|------|
| **适用场景** | 配合 `snuggsi serve` 开发服务器 |

---

### 1.3 可用但需警惕 (Deprecated-but-Compatible)

#### 方式 G: protocol-relative URL（无 `https:`）

> **发现于:** `examples/to-do/index.html`, `examples/cook-book/index.html`

```html
<script src=//unpkg.com/snuggsi></script>
```

| 属性 | 说明 |
|------|------|
| **风险** | 若页面通过 `file://` 或 `http://` 打开，将分别导致加载失败或不安全传输 |
| **建议** | 始终使用 `https://unpkg.com/snuggsi` 显式 HTTPS |

#### 方式 H: 本地 ES module 路径

> **发现于:** `examples/datalist-/index.html`, `examples/multiple-choice/index.html`

```html
<script src=/snuggsi.es></script>
```

| 属性 | 说明 |
|------|------|
| **限制** | 仅在 `snuggsi serve` 开发服务器或仓库根目录静态服务时有效 |
| **风险** | 生产部署时路径无效，会导致 404 |

#### 方式 I: 本地 minified ES module

> **发现于:** `event-target/index.html`

```html
<script src='../dist/snuggsi.min.es'></script>
```

| 属性 | 说明 |
|------|------|
| **限制** | 仓库内部路径，部署需调整 |
---

### 1.4 请勿使用 (Do Not Use)

#### 模式 X1: HTTP CDN（不安全）

> **发现于:** `custom-element-registry/index.html`

```html
<!-- DO NOT USE -->
<script src=http://unpkg.com/snuggsi></script>
```

| 问题 | 说明 |
|------|------|
| **混合内容阻止** | HTTPS 页面中加载 HTTP 脚本会被浏览器静默阻止 |
| **安全风险** | 中间人攻击可篡改脚本内容 |

#### 模式 X2: `<script src=/>` 开发服务器根路径

> **发现于:** `examples/hello-world/`, `examples/autocomplete.html`, `examples/filter.html`,
> `examples/x-flashy.html`, `examples/party-line.html`, `examples/weather-viewer/`,
> `examples/github-ribbon/`, `examples/header-group/`, `examples/input-output.html`,
> `examples/ie.html`, `examples/index.html` 等 11+ 文件

```html
<!-- DO NOT USE in production: only works with snuggsi serve -->
<script src=/></script>
```

| 问题 | 说明 |
|------|------|
| **含义** | 请求当前域名根路径，`snuggsi serve` 会返回编译后的库 |
| **生产环境** | 在静态文件服务器或 CDN 上完全无效 |

#### 模式 X3: webcomponentsjs 1.0.0 polyfill

> **发现于:** `examples/weather-viewer/`, `examples/to-do/`, `examples/datalist-/`,
> `examples/party-line.html`, `examples/input-output.html`, `examples/multiple-choice/`,
> `examples/nav-view/`, `event-target/`, `examples/file-upload/test.html`,
> `examples/options-scanner.html`

```html
<!-- DEPRECATED: HTML Imports polyfill, unnecessary since 2019 -->
<script src=//cdnjs.cloudflare.com/ajax/libs/webcomponentsjs/1.0.0/webcomponents-hi-ce.js></script>
```

| 问题 | 说明 |
|------|------|
| **HTML Imports** | 该 polyfill 主要提供 HTML Imports + Custom Elements v0 支持，两者均已废弃 |
| **现代浏览器** | Custom Elements v1 已原生支持，无需任何 polyfill |
| **额外体积** | 无意义地增加 ~80kB 加载量 |

#### 模式 X4: `<link rel=import>` HTML Imports

> **发现于:** `examples/datalist-/`, `examples/party-line.html`, `examples/input-output.html`,
> `examples/multiple-choice/`, `examples/nav-view/`, `examples/file-upload/test.html`

```html
<!-- REMOVED FROM ALL BROWSERS: HTML Imports spec deprecated 2019 -->
<link rel=import href=/examples/header-group>
```

| 问题 | 说明 |
|------|------|
| **规范状态** | HTML Imports 于 2019 年被 W3C 废弃，Chrome 80+ 已移除支持 |
| **替代方案** | 使用 ES modules 或 snuggsi 的 `<template>` 机制 |

#### 模式 X5: Heroku 免费层 URL

> **发现于:** `examples/weather-viewer/`, `examples/input-output.html`,
> `examples/infinity-calendar/`, `examples/party-line.html`, `examples/datalist-/`,
> `examples/nav-view/`, `examples/to-do/`, `examples/multiple-choice/`, `examples/README.md`

```html
<!-- DEAD: Heroku free tier shut down Nov 28, 2022 -->
<link rel=stylesheet href=https://devpunks.herokuapp.com/typography.css>
```

| 问题 | 说明 |
|------|------|
| **当前状态** | 返回错误页面或超时，导致样式表加载失败 |
| **影响** | 页面样式缺失但不影响 snuggsi 功能 |

#### 模式 X6: `test/` 内部 Node 风格路径

> **发现于:** `test/index.html`

```html
<!-- INTERNAL TEST ONLY -->
<script src=./snuggsi/index.js></script>
```
---

## 2. 选择决策流程图 / Decision Flowchart

```
你的项目是否使用打包工具（Webpack / Rollup / Vite / esbuild）？
|
|-- 是 --> npm install snuggsi
|          import "snuggsi"
|          (打包工具自动解析 package.json "module" 字段)
|
|-- 否 --> 你的项目是否需要支持 IE11 或其他旧浏览器？
           |
           |-- 是 --> 使用 module/nomodule 模式：
           |          <script type=module src=https://unpkg.com/snuggsi/dist/snuggsi.min.es></script>
           |          <script nomodule src=https://unpkg.com/snuggsi/dist/snuggsi.min.js></script>
           |
           |-- 否 --> 你的项目是快速原型 / Demo？
                      |
                      |-- 是 --> 使用简写 CDN：
                      |          <script src=https://unpkg.com/snuggsi></script>
                      |
                      |-- 否 --> 你是否在 snuggsi 仓库内开发？
                                 |
                                 |-- 是 --> 使用 snuggsi serve + <script src=/>
                                 |
                                 |-- 否 --> 使用推荐的 module/nomodule 模式
                                            (同"支持旧浏览器"路径)
```

### 简版决策表

| 场景 | 推荐方式 | 示例代码 |
|------|---------|---------|
| 生产网站（现代浏览器） | A: CDN 简写 | `<script src=https://unpkg.com/snuggsi>` |
| 生产网站（需兼容旧浏览器） | B: module/nomodule | `<script type=module src=https://unpkg.com/snuggsi/dist/snuggsi.min.es>` |
| 构建工具项目 | C: npm + import | `npm i snuggsi` + `import "snuggsi"` |
| 快速原型 / CodePen | A: CDN 简写 | `<script src=https://unpkg.com/snuggsi>` |
| 仓库内开发调试 | E/F: 本地 dist | `<script src=/dist/snuggsi.js>` + `snuggsi serve` |
| 离线/内网部署 | C: 本地文件 | `<script src=vendor/snuggsi.min.es>` |

---

## 3. 文档冲突解决优先级规则

仓库内存在大量互相矛盾的文档与示例。当发现冲突时，按以下优先级从高到低判断：

### 优先级金字塔

```
            +------------------+
            |  Tier 0          |  package.json "exports" 字段
            |  (最高权威)       |  -- Node.js/打包工具的实际解析行为
            +--------+---------+
            +--------+---------+
            |  Tier 1          |  docs/BROWSER-INTEGRATION.md (本文档)
            |  (权威指南)       |  -- 浏览器集成的唯一真相来源
            +--------+---------+
            +--------+---------+
            |  Tier 2          |  README.md (根目录)
            |  (项目概述)       |  -- 快速上手指南，但可能简化
            +--------+---------+
            +--------+---------+
            |  Tier 3          |  examples/options-scanner.html
            |  (标杆示例)       |  -- 唯一使用现代最佳实践的示例
            +--------+---------+
            +--------+---------+
            |  Tier 4          |  其他 examples/*.html
            |  (历史遗留)       |  -- 多数包含已废弃模式，仅供参考
            +--------+---------+
            +--------+---------+
            |  Tier 5          |  CONTRIBUTING.md (两份)
            |  (贡献指南)       |  -- .github/ 版本已过时（引用 Atom 编辑器）
            +------------------+
```

### 冲突解决规则

1. **`package.json` 的 `"exports"` 字段是最终仲裁者**
   - `"import"` -> `./index.es`（ES module 入口）
   - `"require"` -> `./index.es`（注意：虽然键名是 require，实际文件也是 .es）
   - `"default"` -> `./index.js`（CommonJS/浏览器回退）
   - `"unpkg"` -> `./dist/snuggsi.min.es.js`（CDN 入口）
   - `"browser"` -> `./dist/snuggsi.min.es.js`（浏览器打包入口）

2. **当 README 与示例冲突时**
   - README 推荐的 `https://unpkg.com/snuggsi`（显式 HTTPS）优于示例中的 `//unpkg.com`（协议相对）
   - 示例中的 `<script src=/>` 仅限开发环境，README 的 CDN 方式更通用

3. **当两个 CONTRIBUTING.md 冲突时**
   - 根目录 `CONTRIBUTING.md` 是更新、更完整的版本
   - `.github/CONTRIBUTING.md` 引用了 Atom 编辑器（已停止维护），应视为过时

4. **当示例之间冲突时**
   - `examples/options-scanner.html` 是唯一遵循现代最佳实践的示例
   - 其他示例可能包含已废弃的 polyfill、Heroku URL 或 HTML Imports
---

## 4. 向后兼容说明

### 仍然有效的旧模式

| 模式 | 状态 | 说明 |
|------|------|------|
| `<script src=https://unpkg.com/snuggsi>` | OK 有效 | unpkg 自动解析 `"unpkg"` 字段 |
| `<script src=//unpkg.com/snuggsi>` | WARN 有效但不推荐 | 协议相对 URL 在 HTTPS 页面上有效 |
| `<script src=../../dist/snuggsi.js>` | OK 有效 | 仅限仓库内开发 |
| `import "snuggsi"` (打包工具) | OK 有效 | 通过 `"module"` 或 `"exports"` 解析 |

### 已失效或即将失效的模式

| 模式 | 状态 | 失效原因 |
|------|------|---------|
| `<script src=http://unpkg.com/snuggsi>` | FAIL 已失效 | 混合内容阻止 |
| `<script src=/>` (无 snuggsi serve) | FAIL 已失效 | 依赖特定开发服务器 |
| `webcomponentsjs/1.0.0` polyfill | FAIL 不再需要 | Custom Elements v1 已原生支持 |
| `<link rel=import>` | FAIL 已从浏览器移除 | HTML Imports 规范废弃 |
| `devpunks.herokuapp.com` 样式表 | FAIL 已失效 | Heroku 免费层 2022 年 11 月关闭 |
| `require.extensions` (Node.js) | FAIL 已废弃 | 自 Node v0.12 起废弃 |

### 版本兼容性

| snuggsi 版本 | 主要变化 |
|-------------|---------|
| CalVer `2024.12.32-516` | 当前版本，Custom Elements v1，ES module 支持 |
| 早期版本 | 可能依赖 HTML Imports 和 Custom Elements v0 |

> **注意:** 仓库使用 CalVer（日历版本控制），版本号格式为 `YYYY.MM.DD-BUILD`。
> 没有 CHANGELOG.md 或 MIGRATION.md，因此版本间差异需查看 git log。
---

## 5. 可复现验证步骤

### 5.1 验证方式 A: module/nomodule CDN（推荐）

#### 成功测试用例

```html
<!doctype html>
<meta charset=UTF-8>
<title>验证: module/nomodule</title>

<script type=module src=https://unpkg.com/snuggsi/dist/snuggsi.min.es></script>
<script nomodule src=https://unpkg.com/snuggsi/dist/snuggsi.min.js></script>

<test-element>
  <p>{greeting}</p>
</test-element>

<script>
// 使用 snuggsi 的 Element 函数
Element `test-element`
(class extends HTMLElement {
  get greeting () { return "PASS: snuggsi loaded successfully" }
})
</script>

<p id=result></p>
<script>
  // 延迟检查，等待 snuggsi 初始化
  setTimeout(function () {
    var el = document.querySelector('test-element')
    var text = el ? el.textContent.trim() : ''
    document.getElementById('result').textContent =
      text.includes('PASS') ? '✅ 验证通过' : '❌ 验证失败: ' + text
    console.assert(text.includes('PASS'), 'snuggsi loaded correctly')
  }, 1000)
</script>
```

**预期结果:** 页面显示 "PASS: snuggsi loaded successfully"，控制台无错误。

**验证清单:**
- [ ] 浏览器 DevTools -> Network 标签页显示 `snuggsi.es` 状态 200
- [ ] 控制台无 "Failed to load" 错误
- [ ] `customElements.get("test-element")` 返回 class 定义
- [ ] 页面显示替换后的文本

#### 失败测试用例（HTTP 混合内容）

```html
<!doctype html>
<meta charset=UTF-8>
<title>验证: HTTP 应失败</title>

<!-- 故意使用 http:// 以验证混合内容阻止 -->
<script type=module src=http://unpkg.com/snuggsi/dist/snuggsi.min.es></script>

<p>如果你看到这行文字但下方没有内容，说明 HTTP 加载被阻止（预期行为）。</p>
<test-fail id=test><p>{greeting}</p></test-fail>

<script>
  setTimeout(() => {
    const el = document.getElementById("test")
    if (!customElements.get("test-fail")) {
      console.log("EXPECTED: HTTP script was blocked by browser")
    }
  }, 3000)
</script>
```

**预期结果:** 控制台显示 "Mixed Content" 警告，`customElements.get("test-fail")` 返回 `undefined`。

---

### 5.2 验证方式 D: 简写 CDN

```html
<!doctype html>
<meta charset=UTF-8>
<title>验证: 简写 CDN</title>

<script src=https://unpkg.com/snuggsi></script>

<test-shorthand>
  <p>{status}</p>
</test-shorthand>

<script>
// 使用 snuggsi 的 Element 函数
Element `test-shorthand`
(class extends HTMLElement {
  get status () { return "PASS: shorthand CDN works" }
})
</script>
```

**预期结果:** 页面显示 "PASS: shorthand CDN works"。

---

### 5.3 验证方式 B: npm + 打包工具

```bash
# 1. 创建测试项目
mkdir snuggsi-verify && cd snuggsi-verify
npm init -y

# 2. 安装 snuggsi
npm install snuggsi

# 3. 验证 dist 文件存在（仅 minified 版本被发布）
ls node_modules/snuggsi/dist/snuggsi.min.es      # 应存在
ls node_modules/snuggsi/dist/snuggsi.min.es.js   # 应存在
ls node_modules/snuggsi/dist/snuggsi.min.js      # 应存在

# 4. 验证非压缩版本不在 npm 包中
ls node_modules/snuggsi/dist/snuggsi.es           # 应不存在（不在 npm 发布范围）
ls node_modules/snuggsi/dist/snuggsi.js           # 应不存在（不在 npm 发布范围）
```

**注意:** `npm install` 只安装 `files` 字段指定的文件（`/dist/*.min*`），
因此 `dist/snuggsi.es`（非 minified）和 `dist/snuggsi.js`（非 minified）**不会**被安装。

> **重要发现:** `options-scanner.html` 中的 `<script type=module src=//unpkg.com/snuggsi/snuggsi.es>`
> 引用了非压缩版文件。由于 npm 发布的 `files` 限制为 `"/dist/*.min*"`，
> unpkg CDN 实际上**可能无法**提供 `snuggsi.es`（取决于 unpkg 的回退行为）。
> **在使用 npm 或 unpkg 时，请确保引用 `dist/snuggsi.min.es` 路径。**

---

### 5.4 验证 polyfill 不必要性

```html
<!doctype html>
<meta charset=UTF-8>
<title>验证: webcomponentsjs polyfill 不需要</title>

<!-- 不加载 polyfill -->
<script src=https://unpkg.com/snuggsi></script>

<no-polyfill-test>
  <p>{result}</p>
</no-polyfill-test>

<script>
// 使用 snuggsi 的 Element 函数
Element `no-polyfill-test`
(class extends HTMLElement {
  get result () {
    return "PASS: Custom Elements v1 works WITHOUT webcomponentsjs polyfill"
  }
})
</script>

<script>
  console.assert(
    typeof customElements !== "undefined",
    "customElements API is natively available"
  )
  console.assert(
    typeof customElements.define === "function",
    "customElements.define is natively available"
  )
</script>
```

**预期结果:** 页面正常工作，证明 polyfill 完全不需要。
---

## 6. 参考示例文件交叉引用

### 按加载方式分类的示例文件索引

| 加载方式 | 示例文件 | 是否值得参考 | 备注 |
|---------|---------|------------|------|
| **module/nomodule CDN** | `examples/options-scanner.html` | **标杆**（有路径瑕疵） | 唯一使用现代 module/nomodule 模式的示例，但引用了 unpkg 上不存在的 `snuggsi.es` 路径 |
| **HTTPS CDN 简写** | `index.html`, `examples/cook-book/index.html` | 部分 | cook-book 同时包含 `browser-sync.es` |
| **协议相对 CDN** | `examples/to-do/index.html` | 部分 | 同时包含废弃 polyfill 和 Heroku URL |
| **HTTP CDN** | `custom-element-registry/index.html` | 否 | 不安全 |
| **`<script src=/>`** | `examples/hello-world/index.html` 等 10+ 文件 | 否 | 仅开发服务器 |
| **本地 dist 相对** | `examples/add-subtract/index.html` | 部分 | 注释掉了 nomodule 行 |
| **本地 dist 绝对** | `examples/infinity-calendar/index.html` | 部分 | 含 Heroku URL |
| **本地 ES module** | `examples/datalist-/index.html` | 否 | 含 HTML Imports + Heroku + polyfill |
| **内部 test** | `test/index.html` | 否 | 注释掉了 unpkg 引用 |

### 值得深入研究的文件

| 文件 | 原因 |
|------|------|
| `examples/options-scanner.html` | **唯一的 module/nomodule 示例**：使用现代模式，但路径需修正为 `dist/snuggsi.min.es` |
| `index.html` (根目录) | 主 README 对应的演示页面，使用 `https://unpkg.com/snuggsi` |
| `examples/add-subtract/index.html` | 本地 dist 引用，注释中保留了对 nomodule 的考虑 |
| `dist/README.md` | 详细记录了构建管线和文件压缩信息 |
| `bin/README.md` | 记录了所有构建脚本（compile, bundle, transpile, compress） |

---

## 7. 已知文档缺陷与错误清单

### 7.1 严重缺陷（影响使用者）

| # | 位置 | 问题 | 影响 | 建议修复 |
|---|------|------|------|---------|
| D1 | `examples/` 下 10+ 个 HTML 文件 | `<script src=/>` 仅在开发服务器有效 | 新用户复制代码后无法运行 | 替换为 CDN URL 或添加注释说明 |
| D2 | 10 个文件 | `webcomponentsjs/1.0.0` polyfill 已废弃 | 增加无意义的 80kB+ 加载 | 移除或替换为注释说明 |
| D3 | 8 个文件 | `devpunks.herokuapp.com` 样式表已失效 | 页面样式缺失 | 替换为本地 CSS 或移除 |
| D4 | 6 个文件 | `<link rel=import>` HTML Imports | 所有现代浏览器已移除支持 | 替换为 ES module imports |
| D5 | `custom-element-registry/index.html` | `http://unpkg.com` 不安全 | 混合内容阻止 | 改为 `https://` |

### 7.2 文档缺失

| # | 缺失内容 | 影响 | 建议 |
|---|---------|------|------|
| G1 | 无 `CHANGELOG.md` | 无法了解版本间变化 | 创建并维护 |
| G2 | 无 `MIGRATION.md` | 旧版本用户不知如何升级 | 创建迁移指南 |
| G3 | 无 `docs/` 目录 | 所有文档散布在代码中 | 创建 docs/ 并整合 |
| G4 | 多个示例 README 为空白 | 无法理解示例用途 | 补充说明 |
| G5 | `examples/cook-book/` 内容为加密货币 | 名称和内容不匹配 | 重命名或替换内容 |

### 7.3 文档冲突

| # | 冲突位置 | 冲突内容 | 应以哪个为准 |
|---|---------|---------|------------|
| C1 | `CONTRIBUTING.md` (根) vs `.github/CONTRIBUTING.md` | 后者引用 Atom 编辑器（已停止维护） | 根目录版本 |
| C2 | `README.md` vs 示例文件 | README 推荐 HTTPS CDN，示例使用各种方式 | README（HTTPS 显式） |
| C3 | `package.json` `"main"` vs `"exports"` | `"main": "index.es"` 但 `"require"` 也指向 `index.es` | `"exports"` 字段优先 |
| C4 | `package.json` `"files"` vs 示例引用 | `"files": ["/dist/*.min*"]` 但示例引用非 min 版本 | `"files"` 决定 npm 发布内容 |

### 7.4 测试框架碎片化

| 框架 | 位置 | 是否在 `package.json` 中声明 |
|------|------|--------------------------|
| `tape` | 部分测试文件使用 | 未声明为依赖 |
| `node:test` | 较新的测试文件使用 | Node.js 内置 |
| W3C `testharness.js` | `test/`, `token-list/`, `element/`, `custom-element-registry/` | 作为 vendor 引入 |
---

## 附录 A: dist/ 文件清单与用途

| 文件名 | 类型 | 大小 | 说明 | npm 发布 |
|--------|------|------|------|---------|
| `snuggsi.es` | ES module (ES6+) | ~21.9kB | 未压缩的 ES module 构建 | 否 |
| `snuggsi.js` | 经典脚本 (ES5) | ~22.6kB | Buble 转译的 ES5 构建 | 否 |
| `snuggsi.min.es` | ES module (minified) | ~3.9kB | 压缩后的 ES module | 是 |
| `snuggsi.min.es.js` | ES module (minified, .js 后缀) | ~3.9kB | `snuggsi.min.es` 的副本，用于 `"unpkg"` 字段 | 是 |
| `snuggsi.min.js` | 经典脚本 (minified ES5) | ~4.4kB | 压缩后的 ES5 构建 | 是 |
| `*.br` | Brotli 压缩 | ~1.4-1.7kB | 预压缩用于 CDN Content-Encoding | 是 |
| `*.gz` | gzip 压缩 | ~1.6-1.7kB | 预压缩用于 CDN Content-Encoding | 是 |
| `*.deflate` | deflate 压缩 | ~1.6kB | 预压缩变体 | 是 |
| `*.zlib` | zlib 压缩 | ~1.7kB | 预压缩变体 | 是 |

> **关键发现:** `snuggsi.min.es` 和 `snuggsi.min.es.js` 是完全相同的文件（字节数相同），
> `.js` 后缀版本是为了兼容某些不识别 `.es` 扩展名的工具/服务器。

---

## 附录 B: package.json 入口点详解

```json
{
  "main": "index.es",
  "browser": "index.js",
  "module": "./dist/snuggsi.min.es",
  "unpkg": "./dist/snuggsi.min.es.js",
  "exports": {
    ".": {
      "import": "./index.es",
      "require": "./index.es",
      "default": "./index.js",
      "unpkg": "./dist/snuggsi.min.es.js",
      "browser": {
        "default": "./dist/snuggsi.min.es.js"
      }
    },
    "./test": {
      "import": "./test/index.es",
      "require": "./test/index.js",
      "default": "./test/index.js",
      "browser": { "default": "./test/testharness.js" }
    }
  },
  "files": ["/dist/*.min*"]
}
```

### 解析顺序

**场景 1: 浏览器 `<script src=unpkg.com/snuggsi>`**
-> unpkg 读取 `"unpkg"` 字段 -> `./dist/snuggsi.min.es.js`

**场景 2: Webpack `import "snuggsi"`**
-> Webpack 读取 `"module"` 字段 -> `./dist/snuggsi.min.es`
-> 或使用 `"exports"` -> `"import"` -> `./index.es`

**场景 3: Node.js `require("snuggsi")`**
-> Node.js 读取 `"exports"` -> `"require"` -> `./index.es`

**场景 4: `<script type=module>` 直接引用**
-> 浏览器直接请求指定 URL，不经过 package.json 解析
---

## 附录 C: 建议对现有示例文件的补充修改

### C.1 应为所有示例文件添加的标准注释头

```html
<!--
  snuggsi Browser Integration Notice

  WARNING: This example uses <script src=/> which only works
  with the snuggsi serve development server.
  For production, use one of the following:

  Simplest:
  <script src=https://unpkg.com/snuggsi></script>

  Advanced (legacy browser support):
  <script type=module
    src=https://unpkg.com/snuggsi/dist/snuggsi.min.es></script>
  <script nomodule
    src=https://unpkg.com/snuggsi/dist/snuggsi.min.js></script>

  See: docs/BROWSER-INTEGRATION.md
-->
```

### C.2 逐文件修改建议

| 文件 | 修改项 |
|------|--------|
| `examples/hello-world/index.html` | 替换 `<script src=/>` 为 CDN URL；移除 `browser-sync.es` 引用；添加注释头 |
| `examples/to-do/index.html` | 移除 `webcomponentsjs` polyfill；替换 Heroku URL；添加 `type=module`/`nomodule` |
| `examples/cook-book/index.html` | 将 `<script src=//unpkg.com/snuggsi>` 改为显式 HTTPS；重命名目录或替换内容 |
| `examples/weather-viewer/index.html` | 移除 polyfill + Heroku URL + `<script src=/>`；全面重写加载方式 |
| `examples/datalist-/index.html` | 移除 `<link rel=import>` + polyfill + Heroku URL；使用 ES module 替代 |
| `examples/party-line.html` | 移除 polyfill + Heroku URL + `<link rel=import>`；全面重写 |
| `examples/input-output.html` | 移除 polyfill + Heroku URL + `<link rel=import>` |
| `examples/multiple-choice/index.html` | 移除 polyfill + Heroku URL + `<link rel=import>` |
| `examples/nav-view/example.html` | 移除 polyfill + Heroku URL + `<link rel=import>` |
| `examples/infinity-calendar/index.html` | 替换 Heroku URL |
| `examples/add-subtract/index.html` | 取消注释 `nomodule` 行或添加说明 |
| `examples/file-upload/test.html` | 移除 polyfill + `<link rel=import>` |
| `custom-element-registry/index.html` | 将 `http://` 改为 `https://` |
| `examples/README.md` | 替换 `snuggsi.herokuapp.com` 链接；添加集成指南链接 |
| `.github/CONTRIBUTING.md` | 移除 Atom 编辑器引用；与根目录版本合并 |

### C.3 应创建的新文件

| 文件路径 | 内容 |
|---------|------|
| `docs/BROWSER-INTEGRATION.md` | 本文档 |
| `docs/QUICKSTART.md` | 五分钟快速上手（本文档 0 节的独立版本） |
| `CHANGELOG.md` | 版本变更日志 |
| `MIGRATION.md` | 从旧版本/旧模式迁移指南 |
| `examples/_TEMPLATE.html` | 新示例的标准模板，使用正确的加载方式 |

### C.4 `examples/_TEMPLATE.html` 建议内容

```html
<!doctype html>
<!--
  snuggsi - [Component Name]

  This example uses the recommended CDN loading pattern.
  For legacy browser support, use module/nomodule:
  <script type=module src=https://unpkg.com/snuggsi/dist/snuggsi.min.es></script>
  <script nomodule src=https://unpkg.com/snuggsi/dist/snuggsi.min.js></script>

  See: docs/BROWSER-INTEGRATION.md
-->
<title>snuggsi - &lt;[component-name]&gt;</title>

<meta charset=UTF-8>
<meta name=viewport content=width=device-width,initial-scale=1>

<!-- Recommended: CDN shorthand -->
<script src=https://unpkg.com/snuggsi></script>

<style>
  /* Component styles */
  [component-name] {
    display: block;
    padding: 1em;
  }
</style>

<!-- HTML Declaration -->
<component-name>
  Hello {name}!
</component-name>

<script>
// Element Definition
Element `component-name`

// Class Description
(class extends HTMLElement {

  initialize ()
    { console.log('Component initialized') }

  get name ()
    { return 'World 🌎' }
})
</script>
```

---

> **最后更新:** 2026-06-14 | 基于 snuggsi CalVer `2024.12.32-516`
>
> **维护说明:** 本文档应随库版本更新而同步维护。
> 当 `package.json` 的 `"exports"` 字段、`dist/` 文件结构、或 CDN 行为发生变化时，
> 必须更新本文档中的相关章节。