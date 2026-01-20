---
name: site-architect
description: 从关键词聚类数据规划网站架构。分析 clusters.csv 和 keywords.csv，输出页面类型、Taxonomy、关键词映射。适用于 B2B 工业类项目。
allowed-tools: Bash, Read, Write, Glob, Task, AskUserQuestion
user-invocable: true
---

# Site Architect Skill

## 全局配置

```yaml
SKILL_ROOT: ~/.claude/skills/site-architect
TEMPLATES_DIR: ~/.claude/skills/site-architect/templates
DEFAULT_INPUT_DIR: ./out          # keyword-discover 输出目录
DEFAULT_OUTPUT_DIR: ./architecture
```

---

## 核心原则

### SERP 驱动决策
- 使用 `top_urls_json` 分析 Google 已排名的页面类型
- 页面类型由搜索结果决定，而非主观判断

### 一个意图 = 一个聚类 = 一个页面
- 每个 cluster 对应一个目标页面
- 避免关键词蚕食（keyword cannibalization）

### B2B 搜索量阈值（默认）
| 层级 | 搜索量范围 | 说明 |
|------|-----------|------|
| High | > 500 | 核心页面，优先建设 |
| Mid | 100-500 | 重要页面，二期建设 |
| Low | < 100 | 长尾页面，按需建设 |

**备选：百分位自适应**
- Top 10% → High
- 10%-50% → Mid
- Bottom 50% → Low

---

## 数据分片策略

### Layer 1: 按意图分片
```
transactional/  → 产品页、分类页
commercial/     → Landing Page、对比页
informational/  → 博客、指南、FAQ
```

### Layer 2: 按搜索量分层
```
high/   → 优先处理
mid/    → 标准处理
low/    → 批量处理
```

### Layer 3: 按置信度分流
```
confident/      → confidence >= 0.7，自动处理
review_queue/   → confidence < 0.7，人工审核
```

---

## Subagent 架构（8 个）

### Agent 1: 数据概览 (data-overview)
**输入**: clusters.csv, keywords.csv, brief.json
**职责**:
- 统计总体数据规模
- 计算搜索量分布（自动确定阈值）
- 识别意图分布比例
- 生成数据质量报告

**输出**: `01-data-overview.json`
```json
{
  "total_clusters": 150,
  "total_keywords": 5000,
  "volume_distribution": {
    "high": { "count": 15, "threshold": 500 },
    "mid": { "count": 45, "threshold": 100 },
    "low": { "count": 90 }
  },
  "intent_distribution": {
    "transactional": 0.25,
    "commercial": 0.35,
    "informational": 0.40
  },
  "confidence_stats": {
    "high_confidence": 0.72,
    "needs_review": 0.28
  }
}
```

**人工检查点 #1**: 确认阈值设置是否合理

---

### Agent 2: 首页分析 (homepage-analyzer)
**输入**: 过滤后数据（transactional + commercial, high volume）
**职责**:
- 识别品牌核心关键词
- 确定首页主打关键词（1-3个）
- 分析首页应覆盖的语义范围

**输出**: `02-homepage.json`
```json
{
  "primary_keyword": "industrial valves",
  "secondary_keywords": ["valve manufacturer", "valve supplier"],
  "semantic_scope": ["types", "applications", "industries"],
  "recommended_h1": "Industrial Valves Manufacturer",
  "target_clusters": ["cluster_001", "cluster_015"]
}
```

---

### Agent 3: 分类页规划 (category-planner)
**输入**: transactional clusters, high + mid volume
**职责**:
- 识别产品大类（一级分类）
- 规划分类层级结构
- 确定每个分类页的目标关键词

**输出**: `03-categories.json`
```json
{
  "categories": [
    {
      "name": "Ball Valves",
      "slug": "ball-valves",
      "level": 1,
      "target_cluster": "cluster_023",
      "primary_keyword": "ball valves",
      "volume": 1200,
      "subcategories": ["by-material", "by-size", "by-pressure"]
    }
  ]
}
```

**人工检查点 #2**: 确认分类结构是否符合业务逻辑

---

### Agent 4: Taxonomy 发现 (taxonomy-discoverer)
**输入**: 所有 clusters，关注 cluster 名称和关键词模式
**职责**:
- 识别产品属性维度
- 提取 Taxonomy 模式
- 生成属性值列表

**Taxonomy 模式识别规则**:
| 模式 | 关键词特征 | 示例 |
|------|-----------|------|
| by-material | 材料名词 + 产品 | stainless steel valves, brass fittings |
| by-size | 尺寸数字 + 产品 | 2 inch valve, 1/2" fitting |
| by-color | 颜色词 + 产品 | black pipe, red handle |
| by-specification | 规格参数 + 产品 | 150lb flange, class 300 |
| by-thickness | 厚度数值 + 产品 | 3mm plate, schedule 40 |
| by-length | 长度数值 + 产品 | 10ft pipe, 6m tube |
| by-application | 应用场景 + 产品 | marine valve, food grade |
| by-standard | 标准代号 + 产品 | ANSI valve, DIN flange |

**输出**: `04-taxonomy.json`
```json
{
  "dimensions": [
    {
      "type": "by-material",
      "values": ["stainless-steel", "brass", "carbon-steel", "pvc"],
      "clusters": ["cluster_045", "cluster_067"],
      "page_pattern": "/products/{category}/{material}-{product}"
    },
    {
      "type": "by-size",
      "values": ["1/2-inch", "1-inch", "2-inch", "4-inch"],
      "clusters": ["cluster_089", "cluster_102"],
      "page_pattern": "/products/{category}/{size}-{product}"
    }
  ]
}
```

**人工检查点 #3**: 确认 Taxonomy 维度是否完整

---

### Agent 5: Landing Page 规划 (landing-page-planner)
**输入**: commercial clusters, high + mid volume
**职责**:
- 识别高转化意图关键词
- 规划 Landing Page 主题
- 确定 CTA 方向

**SERP 特征识别**:
- `top_urls_json` 包含 /landing/, /solutions/, /services/ → Landing Page
- 关键词含 "best", "top", "vs", "comparison" → 对比型 Landing Page
- 关键词含 "price", "cost", "quote" → 询价型 Landing Page

**输出**: `05-landing-pages.json`
```json
{
  "landing_pages": [
    {
      "type": "solution",
      "title": "Industrial Valve Solutions for Oil & Gas",
      "target_cluster": "cluster_034",
      "primary_keyword": "oil and gas valves",
      "cta_type": "quote_request",
      "url_pattern": "/solutions/oil-gas-valves"
    },
    {
      "type": "comparison",
      "title": "Ball Valve vs Gate Valve",
      "target_cluster": "cluster_056",
      "primary_keyword": "ball valve vs gate valve",
      "cta_type": "consultation",
      "url_pattern": "/guides/ball-valve-vs-gate-valve"
    }
  ]
}
```

---

### Agent 6: 博客规划 (blog-planner)
**输入**: informational clusters
**职责**:
- 识别内容主题
- 规划 Pillar-Cluster 内容结构
- 确定内容优先级

**内容类型识别**:
| 关键词特征 | 内容类型 | 优先级 |
|-----------|---------|--------|
| what is, definition | 定义文章 | Mid |
| how to, guide | 操作指南 | High |
| vs, comparison, difference | 对比文章 | High |
| best, top, review | 榜单文章 | Mid |
| why, benefits, advantages | 价值文章 | Mid |
| types, kinds, categories | 分类文章 | High |

**输出**: `06-blog-plan.json`
```json
{
  "pillar_pages": [
    {
      "title": "Complete Guide to Industrial Valves",
      "cluster_id": "cluster_001",
      "supporting_clusters": ["cluster_012", "cluster_023", "cluster_034"],
      "content_type": "ultimate_guide",
      "word_count_target": 3000
    }
  ],
  "cluster_articles": [
    {
      "title": "How to Choose the Right Ball Valve",
      "cluster_id": "cluster_012",
      "parent_pillar": "Complete Guide to Industrial Valves",
      "content_type": "how_to",
      "word_count_target": 1500
    }
  ]
}
```

**人工检查点 #4**: 确认内容优先级排序

---

### Agent 7: 产品页规划 (product-page-planner)
**输入**: transactional clusters (low volume), taxonomy 数据
**职责**:
- 规划产品详情页结构
- 映射 Taxonomy 到产品页
- 生成产品页 URL 模式

**输出**: `07-product-pages.json`
```json
{
  "product_page_template": {
    "url_pattern": "/products/{category}/{subcategory}/{product-name}",
    "required_sections": ["specifications", "features", "applications", "related-products"],
    "taxonomy_filters": ["material", "size", "pressure-rating"]
  },
  "product_clusters": [
    {
      "cluster_id": "cluster_145",
      "product_type": "2-inch-stainless-steel-ball-valve",
      "taxonomy": {
        "material": "stainless-steel",
        "size": "2-inch",
        "type": "ball-valve"
      },
      "url": "/products/ball-valves/stainless-steel/2-inch-ball-valve"
    }
  ]
}
```

---

### Agent 8: 审查队列 (review-queue)
**输入**: confidence < 0.7 的所有 clusters
**职责**:
- 整理低置信度聚类
- 提供决策建议
- 标记需人工判断的项目

**输出**: `08-review-queue.json`
```json
{
  "needs_review": [
    {
      "cluster_id": "cluster_078",
      "keywords": ["valve repair service", "valve maintenance"],
      "confidence": 0.45,
      "issue": "intent_ambiguous",
      "suggestion": "可能是 service page 或 blog article",
      "options": ["landing_page", "blog_article", "skip"]
    }
  ],
  "auto_skipped": [
    {
      "cluster_id": "cluster_199",
      "reason": "volume_too_low",
      "volume": 5
    }
  ]
}
```

**人工检查点 #5**: 处理审查队列中的项目

---

## 执行流程

### Phase 0: 环境准备
```bash
# 检查输入文件
test -f ./out/clusters.csv && echo "clusters.csv OK" || echo "MISSING"
test -f ./out/keywords.csv && echo "keywords.csv OK" || echo "MISSING"

# 创建输出目录
mkdir -p ./architecture
```

### Phase 1: 数据概览（Agent 1）
```
执行 data-overview subagent
→ 输出 01-data-overview.json
→ 人工检查点 #1: 确认阈值
```

### Phase 2: 核心页面规划（Agent 2-3）
```
并行执行:
- homepage-analyzer → 02-homepage.json
- category-planner → 03-categories.json
→ 人工检查点 #2: 确认分类结构
```

### Phase 3: Taxonomy 与 Landing Page（Agent 4-5）
```
并行执行:
- taxonomy-discoverer → 04-taxonomy.json
- landing-page-planner → 05-landing-pages.json
→ 人工检查点 #3: 确认 Taxonomy
```

### Phase 4: 内容与产品页（Agent 6-7）
```
并行执行:
- blog-planner → 06-blog-plan.json
- product-page-planner → 07-product-pages.json
→ 人工检查点 #4: 确认内容优先级
```

### Phase 5: 审查与合并（Agent 8）
```
执行 review-queue → 08-review-queue.json
→ 人工检查点 #5: 处理审查队列
→ 合并所有 JSON → architecture.yaml
→ 生成 architecture.md（人类可读报告）
```

---

## 输出文件

### 中间文件（JSON）
```
./architecture/
├── 01-data-overview.json
├── 02-homepage.json
├── 03-categories.json
├── 04-taxonomy.json
├── 05-landing-pages.json
├── 06-blog-plan.json
├── 07-product-pages.json
└── 08-review-queue.json
```

### 最终文件
```
./architecture/
├── architecture.yaml    # 完整架构定义
└── architecture.md      # 人类可读报告
```

---

## 快捷命令

| 用户请求 | 执行内容 |
|---------|---------|
| "分析数据" | Phase 0-1 |
| "规划架构" | Phase 0-5（完整流程） |
| "只看分类" | Agent 3 |
| "只看 Taxonomy" | Agent 4 |
| "处理审查队列" | Agent 8 |

---

## 人工检查点汇总

| # | 检查点 | 位置 | 决策内容 |
|---|-------|------|---------|
| 1 | 阈值确认 | Phase 1 后 | 搜索量分层阈值是否合理 |
| 2 | 分类确认 | Phase 2 后 | 分类结构是否符合业务 |
| 3 | Taxonomy 确认 | Phase 3 后 | 属性维度是否完整 |
| 4 | 内容优先级 | Phase 4 后 | 博客内容排序是否正确 |
| 5 | 审查队列 | Phase 5 | 低置信度项目如何处理 |

---

## 错误处理

| 错误 | 解决方案 |
|------|---------|
| clusters.csv 不存在 | 先执行 keyword-discover skill |
| 数据量过大 | 自动启用分批处理 |
| Taxonomy 识别为空 | 可能是非产品类项目，跳过 Agent 4 |
| 所有 cluster 低置信度 | 建议重新执行聚类或调整参数 |
