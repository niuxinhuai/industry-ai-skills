# Contributing / 贡献指南

Thanks for helping improve Industry AI Skills.

感谢你一起完善 Industry AI Skills。

## Skill Criteria

A good skill should:

- Serve a clear industry workflow.
- Produce concrete artifacts, checklists, drafts, or reviews.
- State human-review boundaries where the task touches law, compliance, finance, safety, education, healthcare, customs, or regulated operations.
- Keep `SKILL.md` concise.
- Put longer templates in `references/`.
- Include both English and Chinese reusable templates when possible.

## Skill 标准

一个好的 skill 应该：

- 服务明确的行业工作流。
- 产出具体的材料、检查清单、草案或审核意见。
- 在涉及法律、合规、财务、安全、教育、医疗、海关或受监管运营时标明人工复核边界。
- 保持 `SKILL.md` 简洁。
- 把较长模板放到 `references/`。
- 尽量同时提供英文和中文可复用模板。

## Folder Standard / 目录标准

```text
skills/<skill-name>/
  SKILL.md
  agents/openai.yaml
  references/templates.md
  references/templates.zh-CN.md
```

Use lowercase hyphenated names. Do not add extra documentation inside individual skill folders unless it is directly loaded by the skill.

使用小写英文和连字符命名。单个 skill 目录中不要添加无关文档，除非它会被 skill 明确加载。

## Review Checklist / 审核清单

- No unfinished template text.
- Frontmatter has only `name` and `description`.
- Description clearly says when the skill should trigger.
- Templates are generic and do not include private company data.
- Regulated outputs include a review note.
- Chinese and English docs are both present for reusable templates.

- 没有未完成的模板文本。
- Frontmatter 只包含 `name` 和 `description`。
- `description` 清楚说明何时触发该 skill。
- 模板通用，不包含公司私有数据。
- 受监管输出包含复核提醒。
- 可复用模板同时提供中文和英文文档。
