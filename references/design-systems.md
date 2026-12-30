# 6 大官方设计系统布局与间距参考

> 核验日期：`2026-12-26`。每次项目只选 **1 套**作工程骨架，不要同时混搭两套令牌命名或密度策略。

## 总览对比

| 体系 | 官方入口 | 核心机制 | 适用场景 | 慎用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **Apple HIG** | https://developer.apple.com/design/human-interface-guidelines/layout | 负空间分组、对齐缩进、渐进式披露 | 个人作品集、品牌展示、极简轻工具 | 密集多列表格与重操作后台 |
| **Google Material 3** | https://m3.material.io/foundations/layout/overview | 5 档窗口断点、7 类布局要素、标准多面板模板 | 手机 + 桌面跨端自适应 Web App | 纯桌面海报式单页 |
| **Microsoft Fluent 2** | https://fluent2.microsoft.design/layout | 区分 Responsive 与 Adaptive、内容聚焦 | 轻办公工具、现代文档、专注型 SaaS | 强情绪视觉广告页 |
| **IBM Carbon** | https://carbondesignsystem.com/elements/spacing/overview/ | 2/4/8px 倍数令牌表（`$spacing-01`–`13`）+ 12 列栅格 | 数据看板、监测仪表盘、分析控制台 | 暖调创意展示页（除非刻意做瑞士网格风格） |
| **Atlassian ADS** | https://atlassian.design/foundations/spacing | 8px 基准（`space.100`）语义令牌 + Flex/Grid `gap` | 协作看板、任务流、项目工具 | 大留白品牌专题页 |
| **Ant Design** | https://ant.design/docs/spec/layout | 中文信息密度、6 类企业模板、`48 + 8n` 导航公式 | 中文表单、业务后台、国内管理端 | 高概念广告作品集 |

---

## 1. Apple HIG — Layout
- **入口**：https://developer.apple.com/design/human-interface-guidelines/layout
- **核心要点**：
  - **视觉层级**：按重要性自上而下、从起始侧（leading）到结束侧（trailing）排布，核心内容放顶部与起始侧；适配 RTL 语言镜像。
  - **对齐与缩进**：用对齐表达同级关系，用缩进表达从属层级。
  - **分组与留白**：优先用负空间（negative space）、容器形状或克制的分割线区分关联与非关联内容。
  - **渐进式披露（Progressive Disclosure）**：首屏不堆叠全部选项，通过折叠、菜单、嵌套视图或滚动按需展开。
  - **动态适配**：优雅响应动态字号、窗口缩放、分屏与横竖屏切换。

## 2. Google Material Design 3 — Layout Overview
- **入口**：https://m3.material.io/foundations/layout/overview
- **7 类布局要素**：`Column`（栅格列）、`Fold`（折叠屏铰链/折痕）、`Margin`（内容到屏幕边缘间距）、`Bar`（顶栏/底栏）、`Drag handle`（拖拽手柄）、`Pane`（功能面板容器）、`Rail`（侧边导航栏）。
- **5 档窗口断点**：`Compact` / `Medium` / `Expanded` / `Large` / `Extra-large`。
- **3 套典型模板**：`Feed`（信息流）、`List-detail`（列表-详情双栏）、`Supporting pane`（主内容 + 辅助侧栏）。
- **双向语言**：原生兼顾 LTR 与 RTL 结构镜像。

## 3. Microsoft Fluent 2 — Layout
- **入口**：https://fluent2.microsoft.design/layout
- **Responsive vs Adaptive**：
  - **Responsive（响应式）**：随窗口尺寸平滑缩放、重排、显隐内容。
  - **Adaptive（自适应）**：依托媒体查询和断点，按设备能力切换结构与布局标记。
- **手法**：重定位（Repositioning）、缩放与重构（Scaling & Restructuring），服务于“跨平台自然”“聚焦内容”“普适可用”。

## 4. IBM Carbon — Spacing
- **入口**：https://carbondesignsystem.com/elements/spacing/overview/（注意：间距规范不在 `building-blocks` 下）
- **Spacing Scale 完整令牌表**：

| Token | rem | px | 语义名 |
| :--- | :--- | :--- | :--- |
| `$spacing-01` | 0.125rem | 2px | spacing-3xs |
| `$spacing-02` | 0.25rem | 4px | spacing-2xs |
| `$spacing-03` | 0.5rem | 8px | spacing-xs |
| `$spacing-04` | 0.75rem | 12px | spacing-sm |
| `$spacing-05` | 1rem | 16px | spacing-md |
| `$spacing-06` | 1.5rem | 24px | spacing-lg |
| `$spacing-07` | 2rem | 32px | spacing-xl |
| `$spacing-08` | 2.5rem | 40px | spacing-2xl |
| `$spacing-09` | 3rem | 48px | spacing-3xl |
| `$spacing-10` | 4rem | 64px | spacing-4xl |
| `$spacing-11` | 5rem | 80px | spacing-5xl |
| `$spacing-12` | 6rem | 96px | spacing-6xl |
| `$spacing-13` | 10rem | 160px | spacing-7xl |

- **辅助布局选项**：`center`（居中流体）、`auto`（单侧自动伸缩，用于非对称流体布局）、`gutter`（12 列栅格列间距）。

## 5. Atlassian Design System — Spacing
- **入口**：https://atlassian.design/foundations/spacing
- **基准单位**：`8px`（`space.100`，`0.5rem`），令牌按基准百分比命名，自解释且禁止随意硬编码。
- **常用正向令牌**：
  - `space.0`（0px）、`space.025`（2px / 0.125rem）、`space.050`（4px / 0.25rem）、`space.075`（6px / 0.375rem）
  - `space.100`（8px / 0.5rem）、`space.150`（12px / 0.75rem）、`space.200`（16px / 1rem）、`space.250`（20px / 1.25rem）
  - `space.300`（24px / 1.5rem）、`space.400`（32px）、`space.500`（40px）、`space.600`（48px）、`space.800`（64px）、`space.1000`（80px）
- **负向令牌**：`space.negative.025` 至 `space.negative.400`（`-2px` 到 `-32px`），用于突破容器内边距或元素叠加。
- **工程原则**：优先用 Flexbox / Grid 的 `gap` 由父容器统一管理间距，避免子元素 `margin-bottom` 叠加碰撞。

## 6. Ant Design — Layout
- **入口**：https://ant.design/docs/spec/layout
- **核心思路**：强调秩序美与数学比例，贴合中文信息密度。
- **6 类常见企业模板**：首页（Home）、仪表盘（Dashboard）、列表页（List）、表格页（Table）、详情页（Details）、表单页（Form）。
- **导航高度规范（`48 + 8n`）**：
  - 常规系统：一级导航 `64px`，二级导航 `48px`
  - 落地页/内容页：一级导航 `80px`，二级导航 `56px`
