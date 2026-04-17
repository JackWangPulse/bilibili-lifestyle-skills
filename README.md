# bilibili-lifestyle-pdf

`bilibili-lifestyle-pdf` 是一个 Codex skill，用于把 Bilibili 生活方式类视频整理成可阅读的中文 PDF。它面向旅行、美食、购物、vlog、产品/服务体验、社会观察等内容，强调路线、地点、人物、价格、体验、场景截图和实用结论，而不是课程笔记式整理。

## 目标

- 从 Bilibili 视频链接中获取标题、作者、封面、字幕、音视频和关键画面。
- 根据视频类型选择合适的 PDF 结构，例如旅行路线、美食体验、购物记录、vlog 时间线、社会纪实观察或产品评测。
- 生成自然中文风格的 PDF，保留关键场景、截图、时间戳、实用信息和结论。
- 优先复用已有缓存和中间产物，支持中断后继续生成，避免重复下载和重复转写。
- 不依赖 LaTeX，优先使用 ReportLab、HTML-to-PDF、Playwright print-to-PDF 等直接 PDF 渲染方式。

## 仓库结构

```text
.
├── LICENSE
├── README.md
└── skills/
    └──bilibili-lifestyle-pdf/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

- `SKILL.md`：skill 的主说明文件，定义触发条件、工作流程、输出要求、缓存策略、视频分类、写作风格、PDF 结构和质量检查标准。
- `agents/openai.yaml`：OpenAI/Codex 侧的展示名称、简短描述和默认提示词配置。

## Codex 使用方式

把该目录放在 Codex skills 目录下：

```bash
mkdir -p ~/.codex/skills
cp -R skills/bilibili-lifestyle-skills ~/.codex/skills/
```

当用户向 Codex 提供 Bilibili 视频链接，并要求把视频内容整理成 PDF 时，Codex 会根据 `SKILL.md` 的描述加载并使用该 skill。

示例请求：

```text
帮我把这个 B 站旅行 vlog 做成一份中文 PDF：https://www.bilibili.com/video/BV...
```

```text
这个探店视频整理成 PDF，要有菜单、价格、截图和最后推荐：https://www.bilibili.com/video/BV...
```

```text
把这个社会观察类视频生成一份可读的中文纪实 PDF：https://www.bilibili.com/video/BV...
```

运行时通常会按以下思路执行：

1. 识别 BV 号并建立独立工作目录。
2. 检查是否已有缓存、字幕、封面、音视频、截图和 PDF。
3. 优先使用 `yt-dlp` 获取元数据、字幕、封面和可用视频流。
4. 无字幕时再考虑 Whisper 或 faster-whisper 转写。
5. 按视频类型选择 PDF 结构并挑选关键截图。
6. 生成最终 PDF，并保留必要的支持文件和运行清单。

## 使用场景

适合使用：

- 旅行视频 美食/购物视频 Vlog 社会纪实 产品/服务体验 混合类型视频

## License

仓库保留了根目录下原有的 `LICENSE` 文件。使用、分发或二次修改时，请以该许可证为准。