---
name: writing-workflow
description: 专业写作工作流，支持分析报告、学位论文、技术文档等各类写作场景。提供三种工作模式：1) 单独审查/审稿已有内容；2) 单独撰写新内容（含顺序规划）；3) 撰写后审查。遵循”规划→预检→成文→复审”流程，确保内容质量与逻辑严谨。用户请求”撰写/改写/润色/扩写/审查/审稿”等时使用。
---

# 专业写作工作流

支持分析报告、学位论文、技术文档等多种写作场景，遵循顺序规划、预检、写作、复审的固定流程。

## 工作流

1. 在开始写作前调用 Sequential Thinking MCP（工具：`mcp__sequential-thinking__sequentialthinking`），输出 6-10 条里程碑式目标计划，只写目标不展开；任务非常简单或用户明确要求跳过时可省略计划。
2. 用审稿人视角做预检，参照 `references/paper-reviewer.md` 与 `references/reviewer-guide.md` 判断目标是否清晰、信息是否完整、逻辑是否通顺；若关键信息缺失，先提出最少量澄清问题。
3. 按学术写作规范成文，参照 `references/academic-writing.md`；以连贯段落为主，避免空洞套话与 AI 痕迹，保持术语与符号一致。
4. 写后复审，按审稿标准进行一次内部自查并修正不充分、逻辑跳跃和空洞表达；默认输出修订后的正文，并在正文后附 1-3 句审查简述（不单独成文件、不展开逐句批注）。
5. 仅当用户明确要求“审查/审稿/检查质量”时，输出完整审稿报告，格式按 `references/reviewer-guide.md`；除非用户明确要求生成 MD 文件，否则不要单独生成文件。
6. 文献检索或 Obsidian 操作只在用户明确要求时触发，分别使用 `academic-paper-search` 或 `obsidian-mcp` 技能。

## 硬性约束

- 不编造数据、文献或结论；涉及来源时提示用户补充引用。
- 默认不写程序代码与实现细节，除非用户明确要求。
- 不确定或需要最新信息的内容先说明并请求补充。

## 参考资料

- 学术写作规范：`references/academic-writing.md`
- 论文质量审查：`references/paper-reviewer.md`
- 审稿人细则：`references/reviewer-guide.md`
- 用户额外指示：`references/user-steering.md`
