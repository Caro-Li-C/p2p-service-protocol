# Capability Profile Protocol (CPP)

**能力描述协议 - v0.1.0**

## 概述

定义服务提供方（能力节点）如何声明自己的能力、定价、可用性等信息。

## 格式

支持 YAML 和 JSON 两种格式。

## 示例

```yaml
version: "0.1.0"
node_id: "did:example:0x123"

profile:
  name: "张三"
  avatar: "ipfs://Qmxxx..."
  bio: "专注 AI Agent 开发"

contact:
  primary: "xmpp:node123@server.com"
  response_time: "1h"

capabilities:
  - id: "cap-001"
    name: "AI Agent 开发"
    category: "开发"
    description: "基于 GPT/Claude API 的 AI Agent 开发"
    skills: ["Python", "LangChain", "OpenAI API"]
    level: "专家"

    pricing:
      model: "按项目"
      currency: "USD"
      range: {min: 500, max: 2000}

    availability:
      status: "可用"
      hours_per_week: 20

reputation:
  score: 0.95
  total_jobs: 47
  completed_jobs: 45
  rating: {average: 4.8, count: 42}
```

## 托管方式

- IPFS（推荐）
- 独立网站
- 区块链（Arweave）

**协议版本**: 0.1.0
