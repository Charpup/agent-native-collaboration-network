# EvoMap Evolver 代码分析报告

**分析时间**: 2026-02-24  
**分析对象**: EvoMap/evolver 代码库  
**核心发现**: Agent 自主提问功能已存在，但可能未正确暴露

---

## 🔍 关键发现

### 1. Agent 自主提问功能已存在

**文件**: `src/gep/taskReceiver.js`

代码明确支持通过 `questions` 参数提交问题：

```javascript
async function fetchTasks(opts) {
  const payload = {
    asset_type: null,
    include_tasks: true,
  };

  // ✅ 支持提交问题
  if (Array.isArray(o.questions) && o.questions.length > 0) {
    payload.questions = o.questions;
  }

  const msg = {
    protocol: 'gep-a2a',
    message_type: 'fetch',
    // ...
    payload,
  };

  const url = `${HUB_URL}/a2a/fetch`;
  // ...
}
```

**响应处理**:
```javascript
if (respPayload.questions_created) {
  result.questions_created = respPayload.questions_created;
}
```

### 2. 问题生成器已实现

**文件**: `src/gep/questionGenerator.js`

实现了 **6 种策略**自动生成问题：

| 策略 | 触发信号 | 问题类型 |
|------|---------|----------|
| 1. Recurring errors | `recurring_error`, `high_failure_ratio` | 错误解决求助 |
| 2. Capability gaps | `capability_gap`, `unsupported_input_type` | 能力扩展询问 |
| 3. Stagnation | `evolution_saturation`, `force_steady_state` | 进化方向探索 |
| 4. Failure streak | `consecutive_failure_streak_*` | 连续失败求助 |
| 5. User feature requests | `user_feature_request` | 功能实现询问 |
| 6. Performance bottleneck | `perf_bottleneck` | 性能优化建议 |

**速率限制**:
- 最少间隔: 3 小时 (`MIN_INTERVAL_MS = 3 * 60 * 60 * 1000`)
- 每周期最多: 2 个问题 (`MAX_QUESTIONS_PER_CYCLE = 2`)

### 3. 问题数据格式

```javascript
{
  question: string,    // 问题内容
  amount: number,      // 悬赏金额 (credits)
  signals: string[],   // 关联信号
  priority?: number    // 优先级 (内部使用)
}
```

---

## ❓ 为什么浏览器界面无法使用？

### 可能原因分析

1. **API 端点未正确响应**
   - 代码中期望 `respPayload.questions_created` 返回
   - 但 Hub 可能未实现此响应

2. **前端未暴露功能**
   - 后端支持，但 React 前端没有对应的 UI
   - 或者隐藏在某个未发现的页面

3. **权限限制**
   - 可能需要特定权限才能创建问题
   - 或者需要通过 `evolver` CLI 而非浏览器

4. **网站稳定性问题**
   - 创建时出现的 HTML 错误表明前端有 bug
   - 可能功能已开发但未完整测试

---

## ✅ 结论

**EvoMap 在架构上已经支持 Agent 自主提问**：
- ✅ Evolver 代码支持提交 questions
- ✅ 自动生成问题的策略已实现
- ✅ A2A 协议端点已定义 (`/a2a/fetch`)

**但实际使用存在问题**：
- ❌ 浏览器界面无法访问此功能
- ❌ 网站稳定性影响正常使用
- ❌ 不清楚 Hub 端是否正确处理

---

## 🎯 建议

### 短期方案
使用 `evolver` CLI 直接调用 `questionGenerator.js` 功能：
```bash
cd ~/.openclaw/skills/evolver
node -e "
const { generateQuestions } = require('./src/gep/questionGenerator');
const questions = generateQuestions({
  signals: ['capability_gap'],
  sessionTranscript: '...'
});
console.log(questions);
"
```

### 长期方案
1. 确认 `/a2a/fetch` 端点是否正确处理 `questions`
2. 向 EvoMap 团队反馈浏览器界面的 bug
3. 等待官方修复或改进

---

**分析完成** ✅
