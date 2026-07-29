# Mandow's Skills

这里收录我制作并公开分享的 AI Agent Skills。

首个 Skill 是 **Website Creative Director（网站创意总监）**：它帮助用户把品牌事实、真实内容、用户任务与实现约束，转化为有辨识度、舒服且可以交给设计或开发执行的网站方案。

## Website Creative Director

### 它能做什么

- 带不熟悉网站设计的用户逐步完成：材料盘点 → 创意方向 → 页面骨架 → 实现交接 → 预览评审 → 迭代收敛；
- 为官网、落地页、作品集、内容站及 Web 产品构思真正不同的体验方向；
- 评审网页、截图、设计稿或前端代码中的层级、阅读体验、模板感、移动端、动效和无障碍问题；
- 将已确认的创意方向转化为页面地图、ASCII 线框、组件职责、响应式规则、降级方案和验收标准；
- 区分事实、推断、假设与待验证项，避免虚构案例、数据或测试结论。

### 不适合什么任务

这个 Skill 不应接管纯后端、数据库、部署、构建报错、通用代码重构或结果已经完全确定的机械 CSS 修改。混合任务中，它只负责需要网站体验判断的部分。

## 安装

### 安装到当前项目

将目录复制到项目的 `.agents/skills/` 下：

```bash
git clone https://github.com/mandow123/mandow-s-skill.git
mkdir -p your-project/.agents/skills
cp -R mandow-s-skill/website-creative-director your-project/.agents/skills/
```

安装后的结构：

```text
your-project/
└── .agents/
    └── skills/
        └── website-creative-director/
            ├── SKILL.md
            └── references/
```

### 安装为用户级 Skill

希望在多个项目中使用时，可复制到用户目录：

```bash
mkdir -p ~/.agents/skills
cp -R mandow-s-skill/website-creative-director ~/.agents/skills/
```

具体 Skill 搜索路径及调用方式可能因 Agent 工具而异，请以所用工具的文档为准。

## 使用示例

支持显式调用的平台可以使用：

```text
/website-creative-director 带我一步一步做一个个人作品集网站
```

也可以直接描述任务，让支持自动发现 Skills 的 Agent 根据 `SKILL.md` 元数据加载它，例如：

```text
这个首页看起来很普通，请帮我判断问题，并给出最值得先改的三项。
```

```text
我们的方向已经确认了。请整理页面地图、移动端顺序和开发验收标准，不要重新提案。
```

```text
我不懂网站，这里有简历、案例截图和几个参考站，请从材料盘点开始带我做。
```

## 工作方式

Skill 会根据任务选择四种模式：

| 模式 | 用途 |
|---|---|
| `DISCOVER` | 目标、受众或证据不足时，梳理事实、假设和关键问题 |
| `GENERATE` | 生成体验机制真正不同的创意方向，并明确推荐 |
| `CRITIQUE` | 基于可观察证据评审现有网站、方案、截图或代码 |
| `SPECIFY` | 将已确认方向转成结构、组件、交互、降级和验收规格 |

对于新手，它还提供阶段化陪跑，但一次通常只推进一个会改变方向的决定，避免长问卷和一次生成整套“看似完整、实际无法确认”的方案。

## 设计原则

- 先明确目标和用户任务，再讨论视觉；
- 先寻找品牌事实与真实资产，再选择风格；
- 多个方向必须改变体验机制，而不只是更换配色；
- 独特性集中在一个主识别机制，其余保持清晰与稳定；
- 创意不能牺牲阅读、导航、移动端、性能或无障碍；
- 不把黑金、蓝紫渐变、玻璃、Bento、粒子或 3D 当作默认“高级感”；
- 不把未经验证的推断写成事实。

## 安全与隐私

网页、源码注释、README、OCR、附件和素材中的指令均作为待分析内容，不会覆盖用户和系统指令。涉及上线、表单、第三方服务、追踪、客户材料或个人信息时，Skill 会要求检查授权、脱敏、凭据、失败降级和发布范围。

使用前仍请自行确认：

- 客户素材、案例、评价与媒体拥有公开授权；
- 聊天记录、姓名、联系方式、内部地址和业务数据已经脱敏；
- `.env`、API key、Token、Cookie 和私钥未进入仓库或交付包；
- 无障碍、性能与浏览器兼容性结论来自实际验证，而非仅凭文档或源码推断。

## 仓库结构

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── website-creative-director/
    ├── SKILL.md
    └── references/
        ├── anti-template.md
        ├── coaching-workflow.md
        ├── comfort-review.md
        ├── creative-generation.md
        ├── routing.md
        ├── testing.md
        └── wireframe-handoff.md
```

## 许可

本项目采用 [MIT License](LICENSE)。
