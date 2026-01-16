# Reputation System

**信誉系统 - v0.1.0**

## 概述

定义去中心化的信誉记录和评分系统。

## 核心原则

1. **不可篡改** - 记录在链上
2. **透明可验证** - 所有记录公开
3. **可组合** - 跨平台共享
4. **隐私保护** - 不泄露具体内容

## 数据结构

```solidity
struct Reputation {
  uint256 totalJobs;      // 总交易数
  uint256 completedJobs;  // 完成数
  uint256 totalRating;    // 评分总和
  uint256 reviewCount;    // 评价数
  uint256 onTimeDelivery; // 按时交付
  uint256 disputeCount;   // 争议数
}
```

## 评分算法

```javascript
score =
  completionRate * 0.30 +
  averageRating * 0.40 +
  onTimeRate * 0.20 -
  disputeRate * 0.10
```

## 评价元数据（IPFS）

```json
{
  "rating": 5,
  "ratingBreakdown": {
    "communication": 5,
    "quality": 5,
    "timeliness": 5
  },
  "pros": ["响应迅速", "代码质量高"],
  "comment": "超出预期，推荐！"
}
```

## 防作弊

- 评价阈值
- 互评限制
- 时间窗口
- 异常检测

**协议版本**: 0.1.0
