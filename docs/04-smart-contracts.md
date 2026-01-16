# Smart Contract Templates

**智能合约模板 - v0.1.0**

## 概述

定义服务交易的智能合约模板，实现资金托管、自动释放、争议仲裁。

## 核心合约：ServiceEscrow

### 主要功能

1. **创建任务** - 定义里程碑和金额
2. **资金托管** - 客户存入资金
3. **里程碑管理** - 逐步完成和验收
4. **争议仲裁** - 自动或人工仲裁
5. **取消退款** - 未开始的项目可退款

### 使用示例

```javascript
// 创建任务
await escrow.createJob(
  providerAddress,
  totalAmount,
  tokenAddress,
  milestoneNames,
  milestoneAmounts,
  deadline,
  metadataURI
);

// 资金托管
await escrow.fundJob(jobId, {value: amount});

// 完成里程碑
await escrow.completeMilestone(jobId, milestoneIndex);

// 确认并释放资金
await escrow.confirmMilestone(jobId, milestoneIndex);
```

## 部署

- 主网：待部署
- 测试网：待部署

**协议版本**: 0.1.0
