# Changelog

本文档记录项目的所有重要变更。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### Changed
- 优化 README.md 样式与内容结构
  - 精简冗余内容，合并"提示词目录"和"提示词列表"
  - 重新组织提示词表格，按分类展示
  - 简化导航链接和路线图表格
  - 提升整体可读性

### Added
- 初始化项目结构
- 创建 Cursor 规则文件
- 创建 README.md、CONTRIBUTING.md 等基础文档
- 创建提示词目录结构 (`prompts/`)
- 添加提示词模板示例
- **新增 UP AI 对话版提示词** (`prompts/cv-assistant/up-ai-chat.md`)
  - 职业发展与简历顾问系统提示词
  - 支持 CVList、CVDetail 工具调用
  - 特别针对应届生求职场景优化
- **新增简历翻译助手提示词** (`prompts/cv-assistant/resume-translator.md`)
  - 中英简历翻译专用提示词
  - 输出结构化 JSON 格式
  - 包含完整的专业术语翻译对照
- **新增简历改写助手提示词** (`prompts/cv-assistant/resume-rewriter.md`)
  - 根据目标职位/JD 定向改写简历
  - 保持原文语言和真实性
  - 支持多种职位类型的改写策略
- **新增经历描述生成助手** (`prompts/cv-assistant/experience-generator.md`)
  - 根据草稿信息生成经历描述
  - 支持教育/工作/实习/项目等多种经历类型
  - 支持完整简历生成个人总结
- **新增智能简历创作专家** (`prompts/cv-assistant/resume-creator.md`)
  - 从草稿信息生成完整简历
  - 智能识别学生/职场人身份
  - 自动应用动态内容补充规则
- **新增八字职业推荐大师** (`prompts/cv-assistant/bazi-career.md`)
  - 趣味性职业测试（仅供娱乐）
  - 基于传统命理学生成职业报告
  - 输出结构化 JSON 格式
- **新增简历标题生成助手** (`prompts/cv-assistant/resume-title-generator.md`)
  - 根据简历数据生成简洁标题
  - 格式：姓名_职位_工作年限
- **新增简历内容优化专家** (`prompts/cv-assistant/content-optimizer.md`)
  - 智能识别模块类型，诊断内容问题
  - 支持工作经历、项目经验、技能描述等多模块优化
- **新增简历审查官** (`prompts/cv-assistant/experience-reviewer.md`)
  - 检查经历描述质量问题
  - 输出 3 个核心问题的 JSON 诊断报告

## [0.1.0] - 2025-12-02

### Added
- 🎉 项目创建
- 基础目录结构
- 项目规则配置

