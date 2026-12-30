---
name: ui-layout-skeleton
description: >-
  Build or redesign web pages, portfolios, landing pages, dashboards, and tools
  using a two-layer architecture: one deterministic layout/spacing skeleton from
  6 major Design Systems (Apple HIG, Material 3, Fluent 2, Carbon, Atlassian,
  Ant Design) paired with a distinctive aesthetic skin (compatible with
  frontend-design). Trigger when clean spacing, grids, or layout quality matter.
---

# UI Layout Skeleton（大厂布局骨架 + 创意皮肤）

用**可量化的间距与栅格约束**兜底排版，再叠加项目专属的**审美皮肤**，彻底替代“帮我做高级一点”等模糊指令。若环境中已安装 `frontend-design` 技能，在视觉定调阶段一并读取其反模板原则，但不得破坏本技能的间距梯度。

## Step 1：选定唯一骨架（一次只选 1 套，严禁混搭）

| 目标场景 | 选定骨架 | 核心抓手 |
| :--- | :--- | :--- |
| 极简作品集 / 品牌展示 / 轻工具 | **Apple HIG** | 负空间分组、阅读动线对齐、渐进式披露 |
| 跨端自适应 Web App（手机 + 桌面） | **Material Design 3** | 5 档窗口断点、Feed / List-detail / Supporting pane 模板 |
| 轻办公 / 现代文档 / 专注型 SaaS | **Microsoft Fluent 2** | Responsive 缩放与 Adaptive 重排、克制聚焦 |
| 高密度数据看板 / 控制台 / 分析工具 | **IBM Carbon** | 2/4/8px 严格令牌表 + 12 列栅格 |
| 协作看板 / 任务流 / 团队工具 | **Atlassian ADS** | 8px 基准语义令牌（`space.100`）、容器 `gap` 优先 |
| 中文表单 / 国内业务后台 / 企业系统 | **Ant Design** | 中文信息密度、6 类后台模板、导航 `48 + 8n` |

## Step 2：工程骨架 4 条硬底线

1. **8px 离散梯度（`8pt Scale`）**：所有 `padding / margin / gap` 仅取 `4 / 8 / 12 / 16 / 24 / 32 / 48 / 64px`（精细微调仅允许 `2px`），禁止 `13px / 18px / 22px` 等零散像素值。
2. **容器管间距 + 亲密性层级**：优先用 Flexbox / Grid 的 `gap` 控制同级间距，替代子元素零散 `margin`；严格满足 **`组件内边距 < 同组元素间距 < 区块间留白`**（例：`8px < 16px < 48px`）。
3. **容器宽与行宽上限**：主容器设置合理 `max-width`（如 `1120px`–`1280px`）并居中；正文行宽控制在中文约 `28–40` 字 / 英文 `< 80` 字符，避免宽屏“草稿纸感”。
4. **留白与字阶优先**：用留白和字号/字重对比建立层级，削减多余边框、嵌套卡片、重阴影和无意义分割线。

## Step 3：叠加审美皮肤（协同 `frontend-design`）

- 骨架锁死栅格与间距后，按项目主题定制 **4–6 个语义色板** 与 **1–2 套有辨识度的字体**。
- 只在 **1 个核心焦点**（主标题排版、首屏构图或关键视觉）上大胆突破，其余区域保持克制与秩序。
- 主动规避千篇一律的圆角卡片阵列、默认软灰阴影、全大写 eyebrow 标签和“OA 后台感”。

## Step 4：交付前 3 项量化视觉自检（Visual Audit）

每次生成或大改界面后，逐项核验（支持截图时对照截图）：
1. **梯度一致性**：是否存在偏离 `4/8px` 梯度（或 `2px` 微调）的杂乱间距？
2. **亲密性成立**：相邻区块间的留白是否明显大于组内元素间距？
3. **做减法空间**：能否删掉至少一类冗余边框、装饰卡片或分割线而不影响信息层级？

## 按需参考

- 6 大设计系统完整令牌、断点与已核验官方入口：[design-systems.md](./references/design-systems.md)
- 可直接复制给任意 AI 的双层提示词与自检模板：[prompt-templates.md](./references/prompt-templates.md)
