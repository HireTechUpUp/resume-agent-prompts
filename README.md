# UPCV Prompts

<p align="center">
  分享构建简历与职业发展 Agent 所需的公开提示词
</p>

<p align="center">
  <a href="https://upcv.tech">🌐 在线体验</a> •
  <a href="#-提示词列表">提示词</a> •
  <a href="./CONTRIBUTING.md">贡献</a> •
  <a href="./LICENSE">许可证</a>
</p>

---

## 📚 提示词列表

### 主 Agent

| 提示词 | 描述 | 版本 |
|--------|------|------|
| [UP AI 对话版](./prompts/cv-assistant/up-ai-chat.md) | 面向简历、求职、面试与职业规划的多场景职业伙伴 | 2.0.0 |

### 核心专项能力

| 提示词 | 描述 | 版本 |
|--------|------|------|
| [简历诊断](./prompts/cv-assistant/resume-diagnosis.md) | 从初筛、内容证据、岗位匹配和面试风险角度诊断简历 | 1.0.0 |
| [简历改写](./prompts/cv-assistant/resume-rewriter.md) | 根据目标职位或 JD 生成事实不变的定向版本 | 2.0.0 |
| [简历翻译](./prompts/cv-assistant/resume-translator.md) | 中英互译与多语言本地化，保留原稿和原始事实 | 2.0.0 |
| [简历视觉表达](./prompts/cv-assistant/resume-visual-expression.md) | 用通用 HTML/CSS 原则强化信息层级与岗位叙事 | 1.0.0 |
| [职位推荐](./prompts/cv-assistant/job-recommend.md) | 基于可验证来源搜索、筛选和比较职位机会 | 1.0.0 |
| [面试指导](./prompts/cv-assistant/interview-guide.md) | 面试策略、问题预测、回答练习与模拟面试 | 1.0.0 |
| [职业规划](./prompts/cv-assistant/career-planning.md) | 从现状、目标、差距到行动计划的分阶段规划 | 1.0.0 |

### 独立辅助提示词

| 提示词 | 描述 | 版本 |
|--------|------|------|
| [智能简历创作](./prompts/cv-assistant/resume-creator.md) | 从真实素材逐步生成完整简历，不补写虚构经历 | 3.0.0 |
| [经历描述生成](./prompts/cv-assistant/experience-generator.md) | 基于已提供事实生成经历描述或个人总结 | 2.0.0 |
| [内容优化专家](./prompts/cv-assistant/content-optimizer.md) | 对单个简历模块做事实安全的局部优化 | 2.0.0 |
| [经历审查官](./prompts/cv-assistant/experience-reviewer.md) | 找出单段经历中最影响可信度和说服力的问题 | 2.0.0 |
| [简历标题生成](./prompts/cv-assistant/resume-title-generator.md) | 使用已有信息生成简洁、可区分的简历标题 | 2.0.0 |
| [八字职业趣味解读](./prompts/cv-assistant/bazi-career.md) | 仅供娱乐的叙事提示词，不替代证据型职业规划 | 3.0.0 |

## 🚀 使用方式

1. 选择与当前任务最匹配的提示词
2. 复制文件中“提示词内容”的完整文本
3. 把简历、JD、目标语言等资料作为独立上下文提供
4. 根据实际模型和产品场景做小范围调整，并用真实样例验证

## 🔐 公开边界

本仓库只公开可复用的角色、工作流程、质量标准、真实性约束和人类可读输出要求，不包含 UPCV 内部的：

- 工具名称、调用顺序、参数和返回结构
- JSON / TypeScript schema、数据库字段和服务编排
- 私有商业规则、账号状态或产品运行时上下文

如果你的应用具备搜索、保存、编辑等能力，请在应用侧单独定义对应接口，不要把私有调用协议混入公开提示词。

## 📄 许可证

[MIT License](./LICENSE) © UPCV Team
