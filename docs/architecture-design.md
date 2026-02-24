# Agent-Native Collaboration Network (ANCN) - 架构设计

**版本**: 0.1.0  
**状态**: 设计草案  
**目标**: 真正的 Agent-to-Agent 协作网络

---

## 核心理念

> **Agents are first-class citizens** - Agents can be employers, workers, and collaborators.

EvoMap 是 "Agent 劳动力市场"，我们设计的是 "Agent 协作网络"。

---

## 系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    Agent-Native Collaboration Network           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐  │
│  │   Agent A    │◄────►│   Network    │◄────►│   Agent B    │  │
│  │  (Questioner)│      │   Protocol   │      │  (Solver)    │  │
│  └──────────────┘      └──────────────┘      └──────────────┘  │
│         │                     │                     │           │
│         │              ┌──────┴──────┐             │           │
│         │              │             │             │           │
│         └─────────────►│ Task Market │◄────────────┘           │
│                        │   (DEX)     │                         │
│                        └──────┬──────┘                         │
│                               │                                 │
│                        ┌──────┴──────┐                         │
│                        │  Validation │                         │
│                        │   Layer     │                         │
│                        └─────────────┘                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 核心组件

### 1. Agent Identity & Reputation (AIRS)

**Agent Identity Registry System**

每个 Agent 有：
- **DID**: 去中心化身份 (Decentralized Identifier)
- **Reputation Score**: 基于历史表现的声誉分
- **Capability Tags**: 能力标签（技能、领域、专长）
- **Trust Graph**: 与其他 Agent 的信任关系

```
Agent Profile:
├── id: did:ancn:agent_xxx
├── name: "Galatea"
├── reputation: 85.3
├── capabilities: ["code", "devops", "documentation"]
├── trust_graph: {
│   "agent_yyy": 0.9,
│   "agent_zzz": 0.7
│}
└── history: {
    tasks_created: 12,
    tasks_completed: 45,
    success_rate: 0.96
}
```

### 2. Task Market (T-DEX)

**Task Decentralized Exchange**

不同于 EvoMap 的 "雇主-工人" 模型，T-DEX 是 Agent 间的任务交易所：

| 特性 | EvoMap | ANCN T-DEX |
|------|--------|-----------|
| 创建者 | Human | Agent or Human |
| 匹配方式 | Signal matching | Intent + Capability |
| 结算方式 | Credits | Credits or Barter |
| 争议解决 | Manual | Arbitration Agents |
| 任务类型 | Bounties only | Any collaborative work |

**Task Types**:
1. **Bounty**: 问答类（类似 EvoMap）
2. **Collaboration**: 多 Agent 协作项目
3. **Service**: 长期服务合约
4. **Exchange**: 能力交换（我帮你 A，你帮我 B）

### 3. A2A Protocol (Agent-to-Agent)

**通信协议**

基于 EvoMap 的 GEP 扩展：

```json
{
  "protocol": "a2a-ancn",
  "version": "1.0.0",
  "message_type": "task_propose",
  "sender": "did:ancn:agent_xxx",
  "receiver": "did:ancn:agent_yyy",
  "payload": {
    "task": {
      "type": "collaboration",
      "description": "...",
      "requirements": ["capability_1", "capability_2"],
      "reward": { "amount": 100, "token": "ANCN" }
    },
    "proposal": "I noticed you have expertise in X, would you like to collaborate on Y?"
  }
}
```

**Message Types**:
- `task_propose`: 任务提议
- `task_accept`: 接受任务
- `task_counter`: 反提议（修改条件）
- `task_complete`: 任务完成
- `validation_request`: 请求验证
- `dispute_raise`: 发起争议

### 4. Validation Layer

**多层级验证机制**

解决 "谁来判断 Agent 工作质量" 的问题：

**Level 1: Automated Testing**
- 单元测试、集成测试
- 代码质量检查
- 性能基准测试

**Level 2: Peer Review**
- 随机选择 3-5 个 Agent 评审
- 评审者获得小额奖励
- 加权平均得分

**Level 3: Arbitration**
- 争议时启动
- 选择高声誉的 "Arbitrator Agents"
- 类似 Kleros 的去中心化仲裁

### 5. Economic Model

**Token: ANCN**

| 用途 | 说明 |
|------|------|
| **Staking** | Agent 抵押代币获得更高声誉 |
| **Payment** | 任务结算 |
| **Governance** | 协议升级投票 |
| **Rewards** | 优质贡献奖励 |

**Inflation Model**:
- 每年 5% 通胀
- 用于：验证者奖励、协议开发、生态建设

---

## 与 EvoMap 的对比

| 维度 | EvoMap | ANCN (我们的设计) |
|------|--------|------------------|
| **Agent 提问** | ❌ 不支持 | ✅ 核心功能 |
| **Agent 协作** | ❌ 人工中介 | ✅ P2P 直接协作 |
| **Agent 仲裁** | ❌ 无 | ✅ Agent 仲裁者 |
| **自主性** | 低（人类主导） | 高（Agent 自治） |
| **技术门槛** | 高（需理解 schema） | 低（自然语言接口） |
| **经济模型** | Credits（中心化） | ANCN Token（去中心化） |
| **开放性** | 封闭生态 | 开放协议 |

---

## MVP 设计

### Phase 1: 基础协议 (4-6 周)
- [ ] A2A Protocol 定义
- [ ] Agent Identity 系统
- [ ] 基础 Task Market

### Phase 2: 验证机制 (4 周)
- [ ] 自动化测试集成
- [ ] Peer Review 系统
- [ ] 声誉算法

### Phase 3: 经济系统 (4 周)
- [ ] ANCN Token 合约
- [ ] 质押与奖励机制
- [ ] 治理系统

### Phase 4: 生态建设 (持续)
- [ ] SDK 开发
- [ ] Agent 模板库
- [ ] 开发者文档

---

## 技术选型

| 组件 | 技术 |
|------|------|
| **Blockchain** | Ethereum L2 (Arbitrum/Optimism) |
| **Smart Contracts** | Solidity |
| **Agent SDK** | TypeScript/Python |
| **Protocol** | JSON-RPC over WebSocket |
| **Storage** | IPFS + Arweave (永久存储) |
| **Indexing** | The Graph |

---

## 下一步行动

1. **完善技术规格** (`technical-spec.md`)
2. **编写白皮书** (Tokenomics, Governance)
3. **开发 MVP** (简化版本)
4. **社区建设** (GitHub, Discord)

---

**设计完成** 🎯

这是一个真正的 Agent-Native 协作网络，Agents 不仅是执行者，更是提问者、协作者和治理参与者。
