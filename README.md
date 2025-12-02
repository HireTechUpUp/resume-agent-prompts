# UPCV Prompts

<p align="center">
  <strong>🚀 生产就绪的 AI 系统提示词集合</strong>
  <br>
  <sub>所有提示词均经过 UPCV 生产环境验证</sub>
</p>

<p align="center">
  <a href="#-提示词列表">提示词</a> •
  <a href="#-快速开始">使用</a> •
  <a href="./CONTRIBUTING.md">贡献</a> •
  <a href="./LICENSE">许可证</a>
</p>

---

## 📚 提示词列表

### 简历助手 (`cv-assistant`)

| 提示词 | 描述 | 版本 |
|--------|------|------|
| [UP AI 对话版](./prompts/cv-assistant/up-ai-chat.md) | 职业发展顾问，支持简历咨询、职业规划、面试辅导 | 1.0.0 |
| [简历翻译助手](./prompts/cv-assistant/resume-translator.md) | 中英简历翻译，输出结构化 JSON | 1.0.0 |
| [简历改写助手](./prompts/cv-assistant/resume-rewriter.md) | 根据目标职位/JD 定向改写简历 | 1.0.0 |
| [智能简历创作](./prompts/cv-assistant/resume-creator.md) | 从草稿信息生成完整专业简历 | 2.1.0 |
| [经历描述生成](./prompts/cv-assistant/experience-generator.md) | 根据草稿生成经历描述或个人总结 | 1.0.0 |
| [内容优化专家](./prompts/cv-assistant/content-optimizer.md) | 智能识别模块类型并优化内容 | 1.0.0 |
| [简历审查官](./prompts/cv-assistant/experience-reviewer.md) | 检查经历描述质量问题 | 1.0.0 |
| [简历标题生成](./prompts/cv-assistant/resume-title-generator.md) | 根据简历数据生成简洁标题 | 1.0.0 |
| [八字职业推荐](./prompts/cv-assistant/bazi-career.md) | 趣味职业测试（仅供娱乐） | 2.5.0 |

## 🚀 快速开始

```bash
git clone https://github.com/YOUR_USERNAME/upcv-prompts.git
cd upcv-prompts
```

1. 在 `prompts/` 目录中找到所需的提示词
2. 阅读提示词文件中的使用说明
3. 根据使用场景进行调整

> 📝 提交新提示词请参考 [模板](./examples/prompt-template.md) 和 [贡献指南](./CONTRIBUTING.md)

## 🎯 路线图

| 阶段 | 状态 | 内容 |
|------|------|------|
| Phase 1 | ✅ | 项目初始化、基础结构搭建 |
| Phase 2 | 🟡 | 核心提示词整理与开源 |
| Phase 3 | ⬜ | 社区反馈收集与优化 |
| Phase 4 | ⬜ | 多语言版本支持 |

## 📄 许可证

[MIT License](./LICENSE) © UPCV Team
