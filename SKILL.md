---
name: zhiqi-llm-wiki-agent
description: 把 PDF、文档、会议记录、文章和长期资料整理成持续维护的 Markdown 知识库，并支持查询、知识关联、健康检查和知识图谱生成。用户要求生成、更新、查询或检查个人知识库时使用。
---

# 智企-Markdown知识库

将用户提供的资料沉淀为可长期维护、可交叉引用的 Markdown Wiki。

## 工作入口

- 收录资料：把原始文件放入 `raw/`，执行 `ingest <文件路径>`。
- 查询知识：执行 `query: <问题>`，答案使用 `[[页面名]]` 引用来源页面。
- 健康检查：执行 `python tools/health.py --json`。
- 内容检查：先通过健康检查，再执行 `lint`。
- 构建图谱：执行 `python tools/build_graph.py --open`。

## 必须遵守

- `raw/` 是原始资料层，不修改原文件。
- `wiki/` 是知识库层；每次收录都要同步更新索引、概览和日志。
- 回答查询前先读取 `wiki/index.md`，再读取相关页面。
- 非 Markdown 文件需要转换时，优先使用项目现有的 `tools/file_to_md.py` 或 `tools/pdf2md.py`。
- 需要完整页面格式、收录、查询、检查和图谱规则时，读取 [AGENTS.md](AGENTS.md)。

## 结果要求

完成后说明新增或更新了哪些页面、发现了哪些矛盾或缺口，以及知识库健康检查结果。
