<div align="center">

<sub>OPEN PROMPTS · RESUME · JOB SEARCH · INTERVIEW · CAREER</sub>

# UPCV Prompts

**从一份简历，到一套完整的求职工作流。**

<p>
  面向简历、职位探索、面试准备与职业规划的开源 Agent 提示词库。<br>
  保留真实事实，尊重用户确认，也能独立接入不同模型与产品。
</p>

<p>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/github/license/HireTechUpUp/resume-agent-prompts?style=flat-square&color=1E4AFF"></a>
  <a href="https://github.com/HireTechUpUp/resume-agent-prompts"><img alt="GitHub stars" src="https://img.shields.io/github/stars/HireTechUpUp/resume-agent-prompts?style=flat-square&color=1E4AFF"></a>
</p>

<p>
  <a href="https://upcv.tech"><strong>在线体验</strong></a>
  ·
  <a href="#prompt-library">浏览提示词</a>
  ·
  <a href="#quick-start">快速开始</a>
  ·
  <a href="./CONTRIBUTING.md">参与贡献</a>
</p>

</div>

---

## 从哪里开始

> [!TIP]
> **不知道从哪里开始？** 直接使用 [UP AI 对话版](./prompts/cv-assistant/up-ai-chat.md)。它会判断用户当前最需要解决的问题，再进入合适的专项流程，而不是一次罗列所有能力。

也可以按当前任务直接进入：

<p align="center">
  <a href="./prompts/cv-assistant/resume-creator.md"><strong>创建</strong></a> →
  <a href="./prompts/cv-assistant/resume-diagnosis.md"><strong>诊断</strong></a> →
  <a href="./prompts/cv-assistant/resume-rewriter.md"><strong>改写</strong></a> ·
  <a href="./prompts/cv-assistant/resume-translator.md"><strong>翻译</strong></a> →
  <a href="./prompts/cv-assistant/resume-visual-expression.md"><strong>视觉表达</strong></a> →
  <a href="./prompts/cv-assistant/job-recommend.md"><strong>职位发现</strong></a> →
  <a href="./prompts/cv-assistant/interview-guide.md"><strong>面试准备</strong></a> →
  <a href="./prompts/cv-assistant/career-planning.md"><strong>职业规划</strong></a>
</p>

<a id="prompt-library"></a>

## 7 个核心专项

| 提示词 | 你会得到 |
|:---|:---|
| [简历诊断](./prompts/cv-assistant/resume-diagnosis.md) | 初筛问题、证据强弱、岗位匹配与面试风险 |
| [简历改写](./prompts/cv-assistant/resume-rewriter.md) | 面向目标职位或 JD、事实不变的定向版本 |
| [简历翻译](./prompts/cv-assistant/resume-translator.md) | 保留指标口径与原始事实的多语言版本 |
| [简历视觉表达](./prompts/cv-assistant/resume-visual-expression.md) | 更清晰的信息层级、版式策略与岗位叙事 |
| [职位推荐](./prompts/cv-assistant/job-recommend.md) | 基于可核验来源的职位搜索、筛选与比较 |
| [面试指导](./prompts/cv-assistant/interview-guide.md) | 面试策略、问题预测、回答练习与完整模拟 |
| [职业规划](./prompts/cv-assistant/career-planning.md) | 从现状、方向和差距走向可验证的行动计划 |

## 独立辅助提示词

这些提示词更适合单点调用，也可以组合进自己的 Agent 工作流。

| 提示词 | 适合做什么 |
|:---|:---|
| [智能简历创作](./prompts/cv-assistant/resume-creator.md) | 从真实素材逐步建立完整简历 |
| [经历描述生成](./prompts/cv-assistant/experience-generator.md) | 根据已确认事实生成经历描述或个人总结 |
| [内容优化专家](./prompts/cv-assistant/content-optimizer.md) | 对单个简历模块做事实安全的局部优化 |
| [经历审查官](./prompts/cv-assistant/experience-reviewer.md) | 找出单段经历中最影响可信度与说服力的问题 |
| [简历标题生成](./prompts/cv-assistant/resume-title-generator.md) | 使用已有信息生成简洁、可区分的简历标题 |
| [八字职业趣味解读](./prompts/cv-assistant/bazi-career.md) | 仅供娱乐的叙事体验，不替代证据型职业规划 |

<a id="quick-start"></a>

## 30 秒开始

1. **选择入口**：从主 Agent 开始，或直接选择一个专项提示词。
2. **复制提示词**：复制对应文件中“提示词内容”的完整文本。
3. **提供材料**：把简历、JD、目标语言或职位链接作为独立上下文提供。
4. **验证结果**：用真实样例检查事实、语气和格式，再针对自己的产品做小范围调整。

虚构示例输入：

```text
我要完成：针对目标岗位改写现有简历
目标岗位：产品经理
已有材料：完整简历 + 职位 JD
必须保留：经历、职责边界与所有数据口径
```

## 设计原则

- **Truth first**：没有依据的经历、技能、数字和招聘信息，不进入正式结果。
- **Evidence over impression**：重要判断尽量对应用户材料或可核验来源。
- **User in control**：覆盖、替换或明显改变原内容前，先取得明确确认。
- **Preserve the original**：翻译、改写和大范围调整默认生成独立版本。
- **Human-readable output**：输出应当清晰、通用，便于直接阅读和继续编辑。

> [!IMPORTANT]
> 本仓库只公开可复用的提示词内容，不包含内部工具协议、调用结构、数据 Schema、数据库字段、私有业务编排或产品运行时上下文。应用侧能力应当在自己的系统边界内单独定义。

## 参与共建

| 入口 | 说明 |
|:---|:---|
| [贡献指南](./CONTRIBUTING.md) | 提交新提示词前需要遵循的格式、真实性与公开边界 |
| [提示词模板](./examples/prompt-template.md) | 快速创建结构完整、便于评审的新提示词 |
| [更新记录](./CHANGELOG.md) | 查看版本变化与新增能力 |
| [完整目录](./prompts/cv-assistant/README.md) | 浏览 CV Assistant 分类下的全部提示词 |

---

<div align="center">

<sub>Built and maintained by <strong>UPCV Team</strong></sub>

[Website](https://upcv.tech) · [MIT License](./LICENSE)

</div>
