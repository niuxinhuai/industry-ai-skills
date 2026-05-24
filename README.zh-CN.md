# 行业 AI Skills

[English README](README.md)

这是一个面向 AI 编程代理和 AI 助手工作流的开源行业技能库。

这个仓库关注真实行业交付物，而不是泛泛的提示词。每个 skill 都包含简洁的操作流程、安全边界和可复用模板，帮助 AI 助手产出可审核、可落地的行业材料，同时保留人工复核。

## Skills 列表

| Skill | 适用场景 |
| --- | --- |
| `manufacturing-quality-engineering` | 8D 报告、FMEA、控制计划、PPAP、异常品处理、客户投诉闭环 |
| `cross-border-ecommerce-ops` | 跨境电商 Listing、竞品评论、内容本地化、退货分析、促销规划 |
| `trade-docs-logistics` | 商业发票、装箱单、Incoterms 检查、出货邮件、单证完整性审核 |
| `education-curriculum-design` | 教案、评分量表、测验、分层练习、课程地图 |
| `saas-compliance-readiness` | SOC 2、ISO 27001、GDPR、安全问卷、审计证据准备 |
| `b2b-sales-enablement` | 客户简报、竞品 battlecard、RFP 响应、Demo 脚本、跟进邮件 |
| `real-estate-property-ops` | 租约摘要、维修工单、租客通知、租金表、物业运营 |
| `restaurant-retail-ops` | 菜单工程、门店检查、库存复盘、排班、客户评价回复 |
| `construction-project-controls` | RFI、变更单、送审资料、施工日报、缺陷清单、进度风险、分包协调 |
| `procurement-vendor-management` | RFQ、比价表、供应商评分、交付跟踪、供应风险、采购决策 |
| `hr-people-ops` | JD、面试评分表、入职清单、绩效反馈、员工手册草案 |
| `customer-support-quality` | 工单分流、客服质检、话术模板、升级说明、SLA 复盘、客户声音总结 |
| `finance-ops-controller` | 应收应付、月结清单、预算差异、管理层说明、费用分类 |
| `healthcare-admin-ops` | 医疗行政、预约沟通、保险材料清单、患者行政沟通模板 |
| `legal-ops-contract-review` | 合同摘要、条款矩阵、审批材料、问题清单、法务运营流程 |
| `warehouse-inventory-ops` | 循环盘点、库存差异、补货建议、拣配错误复盘、仓库 SOP |
| `agriculture-farm-ops` | 种植计划、农事记录、投入品台账、采收计划、农场运营检查表 |
| `hospitality-hotel-ops` | 住客消息、客房检查、房态、客诉处理、OTA 回复、酒店交班报告 |

## 仓库结构

```text
skills/
  <skill-name>/
    SKILL.md
    agents/openai.yaml
    references/
      templates.md
      templates.zh-CN.md
```

## 使用方式

把某个 skill 文件夹复制到你的 AI 助手支持的 skills 目录，或者在请求中直接引用这个 skill 文件夹。

示例：

```text
请使用 manufacturing-quality-engineering skill，根据这份客户投诉和检验记录起草一份 8D 报告。
```

如果需要中文模板，请让 AI 加载对应 skill 下的 `references/templates.zh-CN.md`。

## 设计原则

- 面向真实行业交付物，而不是空泛建议。
- 对涉及法律、合规、财务、医疗、安全等领域的任务保留人工复核边界。
- 优先输出结构化模板、检查清单和可执行草案。
- 模板尽量跨公司、跨地区复用。
- 不假装 AI 是律师、审计师、报关员、经纪人、执业医生、持证教师或其他需要资质的角色。

## 贡献

欢迎贡献新的行业 skill。一个好的 skill 应该描述可重复的行业工作流，并同时提供英文和中文模板或检查清单。单个 skill 保持简洁，较长模板放入 `references/`。

## 许可证

MIT。见 [LICENSE](LICENSE)。
