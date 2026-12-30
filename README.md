# ui-layout-skeleton — 大厂布局骨架与创意皮肤

用 6 大官方设计系统的布局与间距规范作为**工程骨架**兜底，再叠加项目专属的**审美皮肤**，替代“帮我做高级一点”等模糊指令。

## 包含文件

```text
ui-layout-skeleton/
├── SKILL.md                         # 核心 4 步流程（选骨架 → 硬底线 → 叠皮肤 → 3 项自检）
├── agents/
│   └── openai.yaml                  # Codex / Agent UI 中文展示名与简介
├── references/
│   ├── design-systems.md            # 6 大设计系统已核验入口、断点与完整间距令牌
│   └── prompt-templates.md          # 3 套可直接复制的提示词与截图自检模板
├── README.md
├── LICENSE
└── .gitignore
```

## 安装与使用

### 1. 作为本地 Skill 安装（Antigravity / Codex）

将本仓库克隆或复制到 `~/.agents/skills/ui-layout-skeleton/`：

```bash
git clone https://github.com/huachen2077-a11y/ui-layout-skeleton.git ~/.agents/skills/ui-layout-skeleton
```

Windows (PowerShell)：

```powershell
git clone https://github.com/huachen2077-a11y/ui-layout-skeleton.git "$env:USERPROFILE\.agents\skills\ui-layout-skeleton"
```

安装后，在制作网页、作品集、看板或工具时会自动按需触发；也可直接提示“按 `ui-layout-skeleton` 来排”。

### 2. 直接复制提示词使用（任意 AI 通用）

打开 [references/prompt-templates.md](./references/prompt-templates.md)，按场景复制对应模板发给 ChatGPT / Claude / Gemini / Cursor 即可：
- **模板 1**：创意展示 / 作品集双层叠加模板（骨架 + 皮肤）
- **模板 2**：工具 / 数据看板高密度模板
- **模板 3**：成品截图量化视觉自检模板（Visual Audit）

## 6 大设计系统骨架选型

每次只选 **1 套**作为唯一工程骨架，严禁混搭：

| 场景 | 骨架 | 核心抓手 | 官方规范 |
| :--- | :--- | :--- | :--- |
| 极简作品集 / 品牌展示 / 轻工具 | **Apple HIG** | 负空间分组、对齐缩进、渐进式披露 | [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) |
| 跨端自适应 Web App（手机 + 桌面） | **Material Design 3** | 5 档窗口断点、多面板标准模板 | [Layout Overview](https://m3.material.io/foundations/layout/overview) |
| 轻办公 / 现代文档 / 专注型 SaaS | **Microsoft Fluent 2** | Responsive 缩放与 Adaptive 重排 | [Layout](https://fluent2.microsoft.design/layout) |
| 高密度数据看板 / 控制台 / 分析工具 | **IBM Carbon** | 2/4/8px 令牌表 + 12 列栅格 | [Spacing](https://carbondesignsystem.com/elements/spacing/overview/) |
| 协作看板 / 任务流 / 团队工具 | **Atlassian ADS** | 8px 基准语义令牌（`space.100`）、容器 `gap` | [Spacing](https://atlassian.design/foundations/spacing) |
| 中文表单 / 国内业务后台 / 企业系统 | **Ant Design** | 中文信息密度、6 类后台模板、`48 + 8n` 导航 | [Layout](https://ant.design/docs/spec/layout) |

## 与 `frontend-design` 协同

若环境中同时安装了 `frontend-design` 技能，在视觉定调阶段一并读取其反模板原则：先用本技能锁死 `4/8px` 间距梯度、容器宽度与亲密性层级，再用 `frontend-design` 定制色板、字体与单一视觉焦点，避免千篇一律的 AI 默认圆角卡片或 OA 后台感。

## License

[MIT](./LICENSE)
