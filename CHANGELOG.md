# Changelog

本文件记录 snuggsi 的版本变更。版本格式为 **CalVer**（日历版本）：`YYYY.MM.DD-BUILD`。

> 完整变更历史请参考 [git tags](https://github.com/devpunks/snuggsi/tags) 和 [nightly workflow](https://github.com/devpunks/snuggsi/actions/workflows/nightly.yml)。

---

## [2024.12.32-516] — 当前版本

### 浏览器集成

- 新增 `docs/BROWSER-INTEGRATION.md` — 浏览器端接入与迁移完整指南
- 新增 `examples/_TEMPLATE.html` — 标准示例模板
- 修复示例文件中的脚本加载方式：将开发模式 `<script src=/>` 替换为 CDN URL
- 移除示例文件中已废弃的 `webcomponentsjs/1.0.0` polyfill（HTML Imports 2019 年已废弃）
- 移除示例文件中的 `<link rel=import>` HTML Imports（已从所有主流浏览器移除）
- 替换已失效的 `devpunks.herokuapp.com` 样式表链接（Heroku 免费层 2022 年 11 月关停）
- 修复 `custom-element-registry/index.html` 中的 HTTP 不安全链接

### 已知问题

- `middleware/browse.es` 中 `module.export`（缺少 's'）导致中间件导出为空
- `package.json` `exports.import` 指向 CommonJS 格式文件 `index.es`
- `tape` 未在 `package.json` 依赖中声明
- CI 中 `build`、`test`、`release` 作业被禁用（`if: false`）
- 存在两份内容冲突的 `CONTRIBUTING.md`（根目录 vs `.github/`）

### 技术债务

- 无 `MIGRATION.md` 迁移指南
- 多个子目录 README 为空白或不完整
- 测试框架碎片化：同时使用 `tape`、`node:test`、W3C `testharness.js`

---

## 版本格式说明

snuggsi 使用 [CalVer](https://calver.org/) 而非 SemVer：

- 格式：`YYYY.MM.DD-BUILD`
- `2024.12.32-516` = 2024 年 12 月第 32 天（约 12 月 28 日）的第 516 次构建
- 发布频率：每日自动发布（通过 nightly GitHub Actions workflow）

> CalVer 哲学详见 [`posts/cal-ver.md`](posts/cal-ver.md)
> 构建脚本详见 [`bin/README.md`](bin/README.md)
