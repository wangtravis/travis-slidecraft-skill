# travis-slidecraft-skill

> Zero-dependency, animation-rich HTML presentation skill for Codex.
> 为 Codex 改写的零依赖、动画丰富 HTML 演示文稿技能。

[中文](#中文文档) | [English](#english-docs)

---

## Credits / 致谢

This Codex skill is adapted from [maverickgao8848/mav-slide-craft-skill](https://github.com/maverickgao8848/mav-slide-craft-skill), whose design system builds on Zara Zhang's [frontend-slides](https://github.com/zarazhangrui/frontend-slides).

It preserves the original SlideCraft strengths while replacing Claude Code-specific workflow assumptions with Codex-compatible instructions, metadata, validation, and workspace conventions.

---

<a name="中文文档"></a>

## 中文文档

### 这是什么？

`travis-slidecraft-skill` 是一个 Codex skill，用来创建单文件、可在浏览器中运行的 HTML 演示文稿。它适合做 pitch deck、课程讲义、会议演讲、产品发布、视觉叙事页面，也可以把已有 PPT/PPTX 转换成网页幻灯片。

生成结果默认是一个自包含 HTML 文件：CSS 和 JavaScript 内联，不依赖构建工具，也不要求用户懂前端。

### 核心特色

| 特性 | 说明 |
|------|------|
| 零依赖 HTML | 单个 HTML 文件即可运行，适合分享、归档和二次编辑 |
| Codex 兼容 | 使用 Codex 的 workspace、`apply_patch`、Browser/Playwright 验证流程 |
| PPT 转换 | 通过 `scripts/extract-pptx.py` 提取 PowerPoint 文本、图片和备注 |
| 11 种视觉风格 | 每种风格都有独立配色、字体、纹理、布局和动画规则 |
| Delight Library | 为每份演示挑选 3 个微交互机制，让页面更有生命力 |
| 视口适配 | 每页必须适配 `100vh/100dvh`，避免幻灯片内部滚动 |
| 可导出 PDF | 通过 `scripts/export-pdf.sh` 生成静态 PDF 快照 |
| 可部署 URL | 通过 `scripts/deploy.sh` 部署到 Vercel 分享 |

### 11 种风格组合

| 序号 | 风格组合 | 核心气质 | 适用场景 |
|------|----------|----------|----------|
| 1 | 数字粗野建筑 Neo-Brutalism + 3D | 粗犷几何、立体深度、混凝土纹理 | 创意机构、Web3、科技初创 |
| 2 | 80年代未来 Retro-Futurism | 霓虹、CRT、复古科技 | 科技发布会、游戏、音乐娱乐 |
| 3 | 极繁实验 Maximalism + Typography | 编辑网格、拼贴、强烈排版 | 创意机构、音乐艺术、时尚品牌 |
| 4 | 天真实验 Naive + Typography | 手绘、贴纸、Rough 风边框 | 教育、儿童产品、手工品牌 |
| 5 | 高端 SaaS Bento + 3D + Liquid Glass | 卡片、磨砂玻璃、产品展示 | SaaS、数据仪表板、产品演示 |
| 6 | 新极简温暖 Neo-Minimalism | 克制留白、颗粒、陶土点缀 | 高端品牌、奢侈品、科技公司 |
| 7 | 孟菲斯派对 Memphis | 几何图案、撞色、层压板纹理 | 创业公司、潮流品牌、教育产品 |
| 8 | 蓝图设计 Blueprint | 工程图纸、标注、等轴测投影 | 建筑工程、技术分享、产品设计 |
| 9 | 编辑杂志 Editorial Magazine | 大号衬线、强留白、专栏网格 | 品牌故事、发布会、作品集 |
| 10 | 深色学院 Dark Academia | 皮革、羊皮纸、烫金、首字下沉 | 知识演讲、历史文化、深度研究 |
| 11 | 侘寂科技 Wabi-Sabi Tech | 和纸、留白、竖排装饰、东方科技 | 可持续设计、人文科技、东方美学 |

### 使用方式

重启 Codex 后，可以这样触发：

```text
使用 $travis-slidecraft-skill 帮我做一个 8 页的 AI 产品发布演示。
```

也可以直接描述任务：

```text
把这个 PPTX 转换成一个有编辑杂志风格的网页演示。
```

Codex 会根据 `SKILL.md` 的流程执行：

1. 判断是新建演示、PPT 转换，还是增强已有 HTML。
2. 收集用途、页数、内容成熟度、是否需要横向模式等信息。
3. 让用户选择 11 种视觉风格之一。
4. 按主题节奏和布局目录规划每一页。
5. 生成单文件 HTML。
6. 使用 `scripts/validate-deck.mjs` 和清单做基础验证。
7. 按需导出 PDF 或部署到 URL。

### 目录结构

```text
travis-slidecraft-skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── combo-*.md
│   ├── design-principles.md
│   ├── html-template.md
│   ├── viewport-base.css
│   ├── textures.css
│   └── delight-library/
├── scripts/
│   ├── deploy.sh
│   ├── export-pdf.sh
│   ├── extract-pptx.py
│   └── validate-deck.mjs
├── examples/
└── requirements.txt
```

### 关键文件

| 文件 | 用途 |
|------|------|
| `SKILL.md` | Codex 触发条件、核心流程和执行规则 |
| `agents/openai.yaml` | Codex UI 元数据 |
| `references/design-principles.md` | 通用设计原则 |
| `references/viewport-base.css` | 必须内联的响应式基础 CSS |
| `references/html-template.md` | HTML 架构、导航、动画和编辑能力参考 |
| `references/combo-*.md` | 11 种视觉风格组合 |
| `references/textures.css` | 真实扫描纹理 data-uri |
| `references/delight-library/` | 微交互机制和选择规则 |
| `scripts/validate-deck.mjs` | 静态校验生成的 HTML deck |
| `scripts/extract-pptx.py` | 提取 PPTX 文本、图片和备注 |
| `scripts/export-pdf.sh` | 导出静态 PDF |
| `scripts/deploy.sh` | 部署到 Vercel |

### 安装到 Codex

把整个目录放到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R travis-slidecraft-skill ~/.codex/skills/travis-slidecraft-skill
```

然后重启 Codex，让新的 skill 被自动发现。

### 可选依赖

核心 HTML 生成不需要依赖。下面能力按需安装：

```bash
# PPTX 转换
pip install python-pptx Pillow

# PDF 导出，首次运行可能会下载 Chromium
npx playwright install chromium

# Vercel 部署
npm install -g vercel
vercel login
```

### 脚本用法

```bash
# 校验 HTML deck
node scripts/validate-deck.mjs presentation.html

# 提取 PPTX
python scripts/extract-pptx.py presentation.pptx output/

# 导出 PDF
bash scripts/export-pdf.sh presentation.html output.pdf

# 部署到 Vercel
bash scripts/deploy.sh ./my-deck/
```

### Codex 改写说明

这个版本做了以下 Codex 适配：

- 项目名统一为 `travis-slidecraft-skill`。
- 将 Claude Code 调用方式改成 `$travis-slidecraft-skill`。
- 将 `AskUserQuestion` 改成 Codex 的普通对话/Plan mode 输入策略。
- 将 `Read tool` 图片查看说明改成 Codex `view_image` 或相关工具。
- 将本地 GUI `open` 流程改成文件链接、Browser 插件或 Playwright 验证。
- 添加 `agents/openai.yaml`。
- 保留原来的设计体系、参考文件、示例和脚本。

---

<a name="english-docs"></a>

## English Docs

### What is this?

`travis-slidecraft-skill` is a Codex skill for creating self-contained, browser-native HTML presentations. It can create decks from scratch, enhance existing HTML decks, or convert PowerPoint/PPTX files into visually distinctive web slides.

The output is usually a single HTML file with inline CSS and JavaScript. No build step, framework, or frontend knowledge is required from the user.

### Key Features

| Feature | Description |
|---------|-------------|
| Zero-dependency HTML | One browser-ready HTML file with inline CSS/JS |
| Codex-ready workflow | Uses Codex workspace conventions, `apply_patch`, Browser/Playwright verification |
| PPTX conversion | Extracts text, images, and notes with `scripts/extract-pptx.py` |
| 11 design systems | Each style includes fonts, colors, textures, layouts, and motion guidance |
| Delight Library | Adds 3 micro-interaction mechanisms per generated deck |
| Viewport fitting | Slides must fit `100vh/100dvh` without internal scrolling |
| PDF export | Uses `scripts/export-pdf.sh` for static PDF snapshots |
| URL deployment | Uses `scripts/deploy.sh` for Vercel sharing |

### Usage

After restarting Codex, invoke it like:

```text
Use $travis-slidecraft-skill to create an 8-slide AI product launch deck.
```

Or describe the task naturally:

```text
Convert this PPTX into an editorial magazine-style HTML presentation.
```

### Installation

Copy the skill folder into Codex's global skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R travis-slidecraft-skill ~/.codex/skills/travis-slidecraft-skill
```

Restart Codex so the new skill is discovered.

### Optional Dependencies

```bash
# PPTX conversion
pip install python-pptx Pillow

# PDF export
npx playwright install chromium

# Vercel deployment
npm install -g vercel
vercel login
```

### Scripts

```bash
node scripts/validate-deck.mjs presentation.html
python scripts/extract-pptx.py presentation.pptx output/
bash scripts/export-pdf.sh presentation.html output.pdf
bash scripts/deploy.sh ./my-deck/
```

### License

See `LICENSE`.
