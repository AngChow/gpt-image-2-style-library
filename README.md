# GPT-Image2 Style Library

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一个 Claude Code / CodeX Skill，用于把用户的出图意图转换成生产级的 **GPT-Image2 / gpt-image-2 提示词**。基于 [awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) 风格库整理而成，覆盖海报、信息图、UI 截图、商品、品牌、插画、角色、场景、文档等多个模板类别和风格标签。

> **这个 skill 只产出 prompt，不调用任何图像生成 API。** 要真正出图，请配合一个独立的图像生成 skill（如 `gpt-image-2`）使用。

## 功能特性

- 从模板类别 / 视觉风格 / 场景标签三个维度匹配最合适的模板
- 内置 22+ 模板（UI 截图、信息图、海报、商品、品牌、建筑、摄影、插画、角色、场景、历史、文档等）
- 每个模板附带：使用场景（中英双语）、构图指引、典型坑位提示、示例案例 ID
- 自动按用户语言（中文 / 英文）输出最终提示词
- 提示词构造遵循固定 6 块结构：主体与任务 / 构图与版式 / 视觉风格与材质 / 文字与标签要求 / 比例与输出格式 / 约束与负面项

## 安装

### 方式一：在 Claude Code / CodeX 中直接安装（推荐）

打开 Claude Code 或 CodeX，直接说：

```
帮我安装这个 skill https://github.com/AngChow/gpt-image-2-style-library.git
```

Claude 会自动完成克隆与注册。

### 方式二：手动安装

```bash
# Claude Code
git clone https://github.com/AngChow/gpt-image-2-style-library.git ~/.claude/skills/gpt-image-2-style-library

# CodeX
git clone https://github.com/AngChow/gpt-image-2-style-library.git ~/.codex/skills/gpt-image-2-style-library
```

Claude Code / CodeX 下次启动时会自动识别该目录为可用 Skill。

## 使用方法

在 Claude Code / CodeX 中显式调用，或在对话中描述你的出图需求即可触发：

```
用 gpt-image-2-style-library 技能生成城市生命系统图谱
```

```
帮我写一个 GPT-Image2 提示词：科技公司年度复盘海报，要有数据可视化元素
```

Claude 会按以下流程响应：

1. 识别用户意图（产品 / 海报 / UI / 信息图 / 品牌 / 摄影 / 插画 / 角色 / 场景 / 历史 / 文档 / 特殊任务）
2. 按"模板类别 → 视觉风格标签 → 场景标签 → 示例案例"顺序匹配
3. 若候选明确则直接给出 prompt；若有 2-3 个候选，则列出选项并请用户选择
4. 输出一份可复制的最终 prompt + 选中的模板名 + 相关示例案例 ID

## 项目结构

```
gpt-image-2-style-library/
├── SKILL.md                          # Skill 定义文件（含触发条件、工作流、输出规则）
├── references/
│   └── style-library.md              # 模板/风格/场景库的详细索引（659 行）
├── LICENSE                           # MIT
├── .gitignore
└── README.md                         # 本文件
```

无任何脚本、无任何 API 调用、无外部依赖。所有内容都是纯 markdown 文档。

## 数据来源

`references/style-library.md` 由上游仓库 [`freestylefly/awesome-gpt-image-2`](https://github.com/freestylefly/awesome-gpt-image-2) 的 `data/style-library.json` 生成。上游更新时，可重新生成该 reference 文件以同步最新模板与风格标签。

## 关联 skill

| 用途 | Skill |
|---|---|
| 生成提示词（本仓库） | `gpt-image-2-style-library` |
| 真正出图（独立 skill） | `gpt-image-2` |

两者解耦，可分别独立使用。

## 许可证

[MIT](LICENSE)
