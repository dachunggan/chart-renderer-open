# 📊 Chart Renderer Open

A modular, registry-driven chart generator for OpenClaw agents. Produces self-contained HTML pages with styled charts and tables — no backend required.

## Features

- **7 chart types** out of the box: heatmap, layered cards, recommendation cards, line chart, dual-axis chart, styled table, text callout
- **Registry-driven modular design** — only loads CSS/JS/docs for chart types actually used, minimizing token waste
- **Zero backend dependency** — generates a single HTML file that works offline, only CDN libraries (Chart.js, html2canvas) are used
- **Screenshot & print ready** — built-in download-to-PNG and print buttons
- **Easy to extend** — add a new chart type with just 3 files (`.css`, `.js`, `.md`) and one registry entry

## Chart Types

| Type | Name | Description |
|------|------|-------------|
| `heatmap` | Matrix Heatmap Table | Multi-row × multi-column numeric matrix with color-coded cells, change arrows, and trend badges |
| `layered` | Tiered Category Cards | Three-tier color-coded cards (strong / moderate / weak) for categorizing items |
| `direction` | Recommendation Cards | Dual-column cards with auto-matched icons and color themes |
| `line` | Multi-series Line Chart | Chart.js multi-line chart with optional data labels |
| `dualAxis` | Dual-axis Line Chart | Chart.js dual Y-axis: primary series (area fill) + secondary series (dashed line) |
| `table` | Styled Table | Clean white-background table with auto-coloring for ↑/↓ indicators |
| `text` | Text Block | Colored callout blocks: success / warning / danger |

## Install

```bash
clawhub install chart-renderer-open
```

Or via OpenClaw CLI:

```bash
openclaw skills install chart-renderer-open
```

## How It Works

1. Agent determines which chart types are needed
2. Reads only the relevant template files (`.md` for data format, `.css`/`.js` for rendering)
3. Assembles data into `CFG` and `SECTIONS` structures per format specs
4. Injects data into the HTML skeleton template via `JSON.parse`
5. Writes the final self-contained HTML file

All data injection uses JSON — safe, no XSS risk from template interpolation.

## Adding a Custom Chart Type

1. Create `{typeName}.css`, `{typeName}.js`, `{typeName}.md` under `chart-renderer-open/templates/types/`
2. In the JS file, register your renderer:
   ```javascript
   registerRenderer('typeName', function(data, uid) {
     return '<div>...</div>';  // return HTML string
   }, function(data, uid) {
     // optional: post-render logic (e.g., Chart.js init)
   });
   ```
3. Add a mapping entry in `chart-renderer-open/templates/registry.json`
4. Document the data format in your `.md` file

## Requirements

- OpenClaw with web channel (for `[embed]` inline preview)
- No API keys, no external services, no binary dependencies

## License

MIT-0 (ClawHub default)

---

# 📊 Chart Renderer Open（中文说明）

一个为 OpenClaw Agent 设计的模块化图表生成器，通过注册表驱动按需组装，生成完全自包含的 HTML 可视化页面，无需任何后端服务。

## 特性

- **7 种图表类型**：热力表、分层卡片、推荐卡片、折线图、双轴折线图、美化表格、文字提示块
- **按需加载** — 只读取实际使用的图表类型对应的 CSS/JS/文档，不浪费 token
- **零后端依赖** — 生成单个 HTML 文件，离线可用，仅使用 CDN 库（Chart.js、html2canvas）
- **截图与打印** — 内置下载为 PNG 图片和打印按钮
- **易于扩展** — 新增图表类型只需 3 个文件（`.css`、`.js`、`.md`）加一行注册表配置

## 图表类型一览

| 类型 | 名称 | 说明 |
|------|------|------|
| `heatmap` | 矩阵热力表 | 多行×多列数值矩阵，按比率自动着色，带变化箭头和趋势徽章 |
| `layered` | 分层卡片 | 三层分色卡片（强/中/弱），适用于分类对比 |
| `direction` | 推荐卡片 | 双栏卡片，根据标题关键词自动匹配图标和配色 |
| `line` | 多系列折线图 | Chart.js 多折线，支持可选数据标签 |
| `dualAxis` | 双轴折线图 | Chart.js 双 Y 轴：主系列面积填充 + 次系列虚线 |
| `table` | 美化表格 | 白底表格，↑↓ 自动着色 |
| `text` | 文字提示块 | 三色色块：成功(绿)/警告(黄)/危险(红) |

## 安装

```bash
clawhub install chart-renderer-open
```

或通过 OpenClaw CLI：

```bash
openclaw skills install chart-renderer-open
```

## 工作原理

1. Agent 根据需求确定需要哪些图表类型
2. 按需读取对应模板文件（`.md` 定义数据格式，`.css`/`.js` 提供渲染逻辑）
3. 按格式规范组装 `CFG` 和 `SECTIONS` 数据结构
4. 通过 `JSON.parse` 将数据注入 HTML 骨架模板（安全，无 XSS 风险）
5. 输出最终的自包含 HTML 文件

## 自定义图表类型

1. 在 `chart-renderer-open/templates/types/` 下创建 `{typeName}.css`、`{typeName}.js`、`{typeName}.md`
2. 在 JS 文件中注册渲染器：
   ```javascript
   registerRenderer('typeName', function(data, uid) {
     return '<div>...</div>';
   }, function(data, uid) {
     // 可选：渲染后逻辑（如 Chart.js 初始化）
   });
   ```
3. 在 `chart-renderer-open/templates/registry.json` 中添加映射
4. 在 `.md` 文件中编写数据格式说明

## 系统要求

- OpenClaw 及 web 渠道（用于 `[embed]` 内嵌预览）
- 无需 API 密钥、外部服务或二进制依赖

## 许可证

MIT-0（ClawHub 默认）
