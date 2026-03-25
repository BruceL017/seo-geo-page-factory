# seo-geo-page-factory

A production-grade skill for generating deployable website pages with built-in SEO and GEO constraints.

This skill is designed to help any compatible agent turn a raw page topic, product description, or page idea into a complete web page deliverable that is:
- clear to users
- structurally sound for search engines
- easier for AI systems to understand and quote
- ready for design, content, and frontend teams to implement

It does **not** guarantee rankings, indexing, or traffic.
It does aim to make output **stable, reusable, compliant, and team-safe**.

---

## What this skill produces

For any supported page request, the skill generates a full output package in a fixed structure:

1. 页面定位
2. SEO / GEO 基础信息
3. 页面信息架构
4. 完整页面文案模板
5. FAQ 模块
6. 结构化数据建议
7. 技术实现与抓取建议
8. 上线质检清单
9. 可直接交付版

This makes the result directly usable by:
- product managers
- SEO/content teams
- designers
- frontend developers
- project owners

---

## Supported page types

The skill can generate templates for pages such as:

- 首页
- 落地页
- 功能页
- 产品页
- 分类页
- 聚合页
- 详情页
- 博客页 / 文章页
- 文档页 / 教程页
- FAQ 页
- 对比页
- 定价页

---

## What “SEO + GEO” means here

This skill does **not** treat SEO as keyword stuffing.
It does **not** treat GEO as hiding prompts for AI models.

Instead, it optimizes for this chain:

**discoverable -> understandable -> quotable -> trustworthy -> convertible**

That means the generated page should aim to be:
- crawlable
- indexable
- semantically clear
- quote-friendly
- structurally valid
- conversion-oriented

---

## Project structure

```text
seo-geo-page-factory/
├── SKILL.md                         # Main skill behavior
├── README.md                        # This file
├── Makefile                         # Local validation commands
├── references/
│   ├── input-contract.md            # Input requirements
│   ├── page-type-playbook.md        # Page-type decision rules
│   ├── seo-geo-rules.md             # Hard SEO/GEO rules
│   ├── output-contract.md           # Fixed output structure
│   ├── schema-playbook.md           # Schema selection rules
│   ├── quality-gates.md             # Quality validation rules
│   └── fallback-rules.md            # Tool/input failure fallback behavior
├── scripts/
│   ├── validate_output.py           # Structure validator
│   └── checklist_scanner.py         # Risk phrase scanner
├── evals/
│   └── evals.json                   # Regression test set and global requirements
└── assets/
    └── page_template_outline.md     # Minimal reusable page skeleton
