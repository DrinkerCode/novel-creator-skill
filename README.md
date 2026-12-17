# novel-creator-skill · AI 长篇小说创作技能包

> AI 长篇小说创作工作流：记忆、大纲、章节写作与质检脚本

## 简介
面向 AI 长篇小说创作的技能包与工作流集合：包含记忆库、大纲分析、章节写作/质检脚本、模板、参考文档与流程配置。

## 功能与内容
- SKILL.md 技能说明与工作流
- scripts/ 自动写作、章节合成、质检脚本
- templates/ 与 references/ 模板与参考
- 00_memory ~ 05_assets 项目化结构

## 技术栈
Markdown、Python、JSON

## 目录结构
```text
novel-creator-skill/
├── 00_memory/
├── 01_analysis/
├── 02_knowledge_base/
├── 03_manuscript/
├── 04_editing/
├── 05_assets/
├── assets/
├── docs/
├── plans/
├── references/
├── scripts/
├── templates/
├── .gitignore
├── CLAUDE.md
├── novel-creator.json
├── novel-creator.md
├── README.md
├── SKILL.md
```

## 运行说明
按 SKILL.md 说明使用

## 备注
无。
本仓库由本地项目整理后上传：已剔除 node_modules、虚拟环境、构建产物、模型权重、数据库等大文件，敏感配置（.env、API Key、口令）已移除或脱敏。
