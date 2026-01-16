# Discovery Protocol (DP)

**节点发现协议 - v0.1.0**

## 概述

定义如何发现和匹配能力节点（服务提供方）。

## 核心机制

基于 DHT (Distributed Hash Table) 的去中心化发现。

## 发现流程

```
1. 需求方发起查询（如 "AI Agent 开发，预算 $1500"）
2. DHT 查找匹配的关键字
3. 返回候选节点列表
4. AI 语义匹配和排序
5. 返回 Top N 给用户
```

## API 示例

```javascript
const results = await discovery.query({
  keywords: ["ai-agent", "python"],
  filters: {
    min_budget: 500,
    max_budget: 2000
  },
  limit: 10
});
```

## 匹配算法

- 关键字匹配
- 语义匹配（使用 Embedding）
- 信誉评分
- 可用性权重

**协议版本**: 0.1.0
