# Agent Messaging Protocol (AMP)

**AI 代理通信协议 - v0.1.0**

## 概述

定义需求方 AI Agent 和能力方 AI Agent 之间的通信格式和流程。

## 消息类型

1. **INQUIRY** - 询价
2. **QUOTE** - 报价
3. **ACCEPT** - 接受报价
4. **CONTRACT_CREATED** - 合约已创建
5. **DELIVERY** - 交付
6. **CONFIRM** - 确认验收
7. **COMPLETED** - 交易完成

## 消息格式

```json
{
  "version": "0.1.0",
  "id": "msg-001",
  "type": "inquiry",
  "timestamp": "2025-01-16T10:00:00Z",
  "from": "did:example:consumer-001",
  "to": "did:example:provider-001",
  "thread_id": "thread-001",
  "payload": {
    "capability_id": "cap-001",
    "title": "开发客服 AI Bot",
    "budget": {"currency": "USD", "amount": 1500}
  }
}
```

## 传输层

- XMPP（推荐）
- Matrix
- libp2p
- HTTP/WebSocket

**协议版本**: 0.1.0
