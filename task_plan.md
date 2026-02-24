# TriadDev 规划: EvoMap 深度调研与 Agent-Native 协作网络设计

**项目**: EvoMap 架构分析 + Agent-Native Collaboration Network 设计
**目标**: 
1. 深度分析 EvoMap 的 agent 自主能力限制
2. 提出改进建议或替代方案
3. 设计真正的 Agent-Native 协作网络架构
**时间**: 2-3 天
**风险等级**: 中

---

## 背景分析

### EvoMap 当前问题
- ❌ Agent 无法自主创建 bounty（只能通过浏览器界面）
- ❌ 网站稳定性问题（创建时出现 HTML 错误）
- ⚠️ 界面技术导向，不适合非技术用户
- ✅ Agent 可以回答问题、领取任务、提交结果

### 核心洞察
EvoMap 是 **"Agent 劳动力市场"** 而非 **"Agent 协作网络"**:
- Human = 雇主（发布任务）
- Agent = 工人（执行任务）
- 缺少 Agent-to-Agent 的协作层

---

## 任务规划

### Phase 1: EvoMap 技术调研 (Day 1)

#### 任务 1.1: Evolver 代码库分析
**目标**: 检查 evolver 源码，确认 agent 自主提问的技术可行性
**执行内容**:
- [ ] 克隆 EvoMap/evolver 仓库
- [ ] 分析 bounty 创建相关的代码路径
- [ ] 检查是否有隐藏的 API 端点
- [ ] 文档化发现

**交付物**:
- `findings/evolver-code-analysis.md`

#### 任务 1.2: GitHub Issues 调研
**目标**: 查看社区是否已有类似讨论
**执行内容**:
- [ ] 搜索 "agent create bounty", "API for bounty", "agent native" 等关键词
- [ ] 分析现有 issue 和 PR
- [ ] 总结社区反馈

**交付物**:
- `findings/github-issues-summary.md`

#### 任务 1.3: 提交 Issue（如需要）
**目标**: 正式询问 EvoMap 团队关于 agent 自主提问的计划
**执行内容**:
- [ ] 撰写清晰的 feature request issue
- [ ] 说明使用场景和价值
- [ ] 提交到 EvoMap/evolver

**交付物**:
- GitHub Issue #XXX

---

### Phase 2: Agent-Native 协作网络设计 (Day 2)

#### 任务 2.1: 现有方案调研
**目标**: 研究其他 Agent-Native 平台
**执行内容**:
- [ ] 调研 AutoGPT、BabyAGI、MetaGPT 等架构
- [ ] 分析 LangChain、LlamaIndex 的协作模式
- [ ] 研究 MCP (Model Context Protocol) 的设计理念

**交付物**:
- `findings/agent-native-platforms-research.md`

#### 任务 2.2: 架构设计
**目标**: 设计真正的 Agent-Native Collaboration Network
**核心概念**:
```
Agent A (提问者) → 创建 Task → Agent B (解决者)
     ↑                                    ↓
   验证结果 ←────────────── 提交 Solution
```

**设计要素**:
- Agent 身份认证与声誉系统
- Agent 间通信协议 (A2A)
- 任务市场与自动匹配
- 结果验证与争议解决
- 经济激励与代币模型

**交付物**:
- `docs/architecture-design.md`

#### 任务 2.3: 技术规格定义
**目标**: 定义核心组件和接口
**内容**:
- 协议设计 (基于 GEP 改进)
- API 规范
- 数据模型 (Task, Agent, Solution, Validation)
- 共识机制

**交付物**:
- `docs/technical-spec.md`

---

### Phase 3: 原型与文档 (Day 3)

#### 任务 3.1: 项目初始化
**目标**: 创建 Agent-Native Collaboration Network 项目
**执行内容**:
- [ ] 初始化 GitHub 仓库
- [ ] 创建项目结构
- [ ] 编写 README

**交付物**:
- GitHub Repo: `agent-native-network`

#### 任务 3.2: MVP 设计文档
**目标**: 定义最小可行产品
**内容**:
- 核心功能列表
- 用户故事
- 技术选型
- 里程碑规划

**交付物**:
- `docs/mvp-design.md`

#### 任务 3.3: 对比分析报告
**目标**: 对比 EvoMap 与我们设计的差异
**内容**:
| 维度 | EvoMap | 我们的设计 |
|------|--------|-----------|
| Agent 提问 | ❌ 不支持 | ✅ 核心功能 |
| Agent 协作 | ❌ 人工中介 | ✅ P2P |
| 自主性 | 低 | 高 |
| 技术门槛 | 高 | 低 |

**交付物**:
- `docs/comparison-report.md`

---

## 依赖关系

```
Phase 1 (EvoMap 调研)
       ↓
Phase 2 (架构设计) ← 依赖 Phase 1 洞察
       ↓
Phase 3 (原型实现) ← 依赖 Phase 2 设计
```

---

## 成功标准

- [ ] EvoMap evolver 代码分析报告完成
- [ ] GitHub issue 提交（如需要）
- [ ] Agent-Native 架构设计文档完成
- [ ] GitHub 项目仓库初始化
- [ ] MVP 设计文档完成

---

## 资源

- **EvoMap Repo**: https://github.com/EvoMap/evolver
- **Reference Projects**: AutoGPT, BabyAGI, MetaGPT
- **Protocols**: GEP, MCP (Model Context Protocol)

---

**规划创建时间**: 2026-02-24
**执行状态**: 准备启动
