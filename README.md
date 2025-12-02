# UPCV Prompts

<p align="center">
  <strong>🚀 开源的 AI 系统提示词集合</strong>
</p>

<p align="center">
  <a href="#-特性">特性</a> •
  <a href="#-快速开始">快速开始</a> •
  <a href="#-提示词目录">提示词目录</a> •
  <a href="#-贡献指南">贡献指南</a> •
  <a href="#-许可证">许可证</a>
</p>

---

## 📖 简介

本项目开源 UPCV 产品中使用的 AI 系统提示词集合。这些提示词经过实际生产环境验证，可用于构建高质量的 AI 应用。

## ✨ 特性

- 🎯 **生产就绪** - 所有提示词均经过实际应用验证
- 📚 **分类清晰** - 按使用场景分类，便于查找
- 🔄 **持续更新** - 根据实践反馈不断优化
- 📝 **文档完善** - 每个提示词都有详细的使用说明
- 🤝 **社区驱动** - 欢迎贡献和改进

## 🚀 快速开始

### 浏览提示词

```bash
# 克隆仓库
git clone https://github.com/YOUR_USERNAME/upcv-prompts.git

# 进入目录
cd upcv-prompts

# 浏览提示词
ls prompts/
```

### 使用提示词

1. 在 `prompts/` 目录中找到所需的提示词
2. 阅读提示词文件中的使用说明
3. 根据你的使用场景进行调整

## 📁 提示词目录

```
prompts/
├── cv-assistant/      # 简历助手相关提示词
├── code-review/       # 代码审查相关提示词
├── writing/           # 写作辅助相关提示词
├── translation/       # 翻译相关提示词
└── general/           # 通用提示词
```

## 📚 提示词列表

| 名称 | 分类 | 描述 | 版本 |
|------|------|------|------|
| [UP AI 对话版](./prompts/cv-assistant/up-ai-chat.md) | cv-assistant | 职业发展与简历顾问，支持简历咨询、职业规划、面试辅导 | 1.0.0 |
| [简历翻译助手](./prompts/cv-assistant/resume-translator.md) | cv-assistant | 中英简历翻译，输出结构化 JSON 格式 | 1.0.0 |
| [简历改写助手](./prompts/cv-assistant/resume-rewriter.md) | cv-assistant | 根据目标职位/JD 定向改写简历 | 1.0.0 |
| [经历描述生成](./prompts/cv-assistant/experience-generator.md) | cv-assistant | 根据草稿信息生成经历描述或个人总结 | 1.0.0 |
| [智能简历创作](./prompts/cv-assistant/resume-creator.md) | cv-assistant | 从草稿信息生成完整专业简历 | 2.1.0 |
| [八字职业推荐](./prompts/cv-assistant/bazi-career.md) | cv-assistant | 趣味职业测试（仅供娱乐） | 2.5.0 |
| [简历标题生成](./prompts/cv-assistant/resume-title-generator.md) | cv-assistant | 根据简历数据生成简洁标题 | 1.0.0 |
| [内容优化专家](./prompts/cv-assistant/content-optimizer.md) | cv-assistant | 智能识别模块类型并优化内容 | 1.0.0 |
| [简历审查官](./prompts/cv-assistant/experience-reviewer.md) | cv-assistant | 检查经历描述质量问题 | 1.0.0 |

## 🤝 贡献指南

我们欢迎社区贡献！请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解如何参与。

### 提交提示词

1. Fork 本仓库
2. 创建你的特性分支 (`git checkout -b feature/new-prompt`)
3. 按照 `prompts/` 目录下的模板格式创建提示词
4. 提交你的更改 (`git commit -m 'Add: 新增xxx提示词'`)
5. 推送到分支 (`git push origin feature/new-prompt`)
6. 创建 Pull Request

### 提示词格式

请参考 `examples/prompt-template.md` 了解标准格式。

## 🎯 路线图

| 阶段 | 状态 | 内容 |
|------|------|------|
| Phase 1 | ✅ 已完成 | 项目初始化、基础结构搭建 |
| Phase 2 | 🟡 进行中 | 核心提示词整理与开源（已添加 UP AI 对话版） |
| Phase 3 | ⬜ 待开始 | 社区反馈收集与优化 |
| Phase 4 | ⬜ 待开始 | 多语言版本支持 |

## 📄 许可证

本项目采用 [MIT License](./LICENSE) 开源协议。

## 🙏 致谢

感谢所有贡献者和 UPCV 用户的支持！

---

<p align="center">
  Made with ❤️ by UPCV Team
</p>

