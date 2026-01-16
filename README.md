# P2P Service Protocol

**去中心化的 AI 时代服务交易协议**

---

## 愿景

在 AI 时代，每个人都可以配置一个 AI Agent。让需求方的 AI Agent 和能力方的 AI Agent 直接对接，无需平台。

```
需求节点 ←→ 能力节点（AI 自动匹配）
```

---

## 核心问题

1. **能力节点怎么声明自己的能力？** → Capability Profile
2. **AI Agent 之间怎么通信？** → Agent Messaging Protocol
3. **怎么找到匹配的节点？** → Discovery Protocol
4. **怎么安全交易？** → Smart Contract Templates
5. **怎么建立信任？** → Reputation System

---

## 协议组成

### 1. Capability Profile Protocol (CPP)
- 定义能力描述的标准格式
- YAML/JSON Schema
- 支持技能、定价、可用性、信誉

### 2. Agent Messaging Protocol (AMP)
- AI Agent 之间的通信格式
- 消息类型：询价、报价、确认、交付、验收
- 基于 JSON-RPC 标准

### 3. Discovery Protocol (DP)
- 去中心化节点发现
- 基于 DHT (Distributed Hash Table)
- 支持语义匹配（AI 理解需求）

### 4. Escrow Contract Protocol (ECP)
- 智能合约模板库
- 资金托管、自动释放
- 支持争议仲裁

### 5. Reputation Protocol (RP)
- 链上信誉记录
- 不可篡改的交易历史
- 信誉评分算法

---

## 使用流程

### 能力节点（服务提供方）

1. 创建 Capability Profile（描述你会什么）
2. 托管在 IPFS 或独立站
3. 运行 AI Agent（24/7 在线）
4. 等待需求方的 AI 联系

### 需求节点（客户）

1. 我的 AI 理解我的需求
2. 扫描全网 Capability Profiles
3. 匹配到合适的能力节点
4. AI 之间自动协商、定价
5. 智能合约托管资金
6. 交付、验收、付款

---

## 为什么是现在？

| 技术 | 现状 |
|------|------|
| AI Agent | GPT-4、Claude 已经很强 |
| 智能合约 | Ethereum、Solana 成熟 |
| 去中心化存储 | IPFS 可用 |
| 去中心化通信 | libp2p、Matrix 成熟 |
| 市场需求 | 平台抽成太高，人想逃离 |

**时机到了，但没有现成的协议。**

---

## 与现有方案的区别

| 平台 | 本协议 |
|------|--------|
| 中心化 | 去中心化 |
| 抽成 20-30% | 抽成 0-1%（覆盖成本） |
| 黑箱操作 | 完全透明 |
| 规则随时变 | 写死在智能合约 |
| 拥有用户数据 | 用户拥有数据 |

---

## 当前状态

- **版本**: 0.1.0-alpha
- **状态**: 设计阶段
- **开源**: MIT License

---

## 参与贡献

这是开放协议，欢迎所有人参与：

1. Fork 本仓库
2. 提交 Issue 或 PR
3. 加入讨论：[待添加]

---

## License

MIT

---

**让我们一起干掉平台。**
