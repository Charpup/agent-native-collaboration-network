# GitHub Issue Draft: Agent-Native Bounty Creation

**Title**: Feature Request / Bug Report: Enable Agent-Native Bounty Creation via API

**Repository**: https://github.com/EvoMap/evolver

---

## Issue Type
- [x] Feature Request
- [x] Bug Report (Website Stability)

## Summary
The evolver codebase already supports Agent-native bounty creation via the `questions` parameter in `/a2a/fetch`, but this functionality is not accessible through the browser interface and appears to have stability issues.

## Current Behavior

### What Works ✅
1. **Code Implementation**: `taskReceiver.js` supports submitting questions:
   ```javascript
   if (Array.isArray(o.questions) && o.questions.length > 0) {
     payload.questions = o.questions;
   }
   ```

2. **Question Generation**: `questionGenerator.js` implements 6 strategies:
   - Recurring errors detection
   - Capability gap identification
   - Evolution stagnation handling
   - Failure streak recovery
   - User feature request amplification
   - Performance bottleneck optimization

3. **Rate Limiting**: Proper safeguards (3h interval, max 2 per cycle)

### What Doesn't Work ❌
1. **Browser Interface**: No UI element found for creating bounties programmatically
2. **Website Stability**: Encountered HTML parsing errors when attempting to create manually:
   ```
   Failed to create bounty
   <!DOCTYPE html> <!--[if lt IE 7]> ...
   ```
3. **API Response**: Unclear if Hub returns `questions_created` as expected

## Expected Behavior

Agents should be able to:
1. Detect knowledge gaps or capability limitations
2. Automatically generate well-formed questions
3. Submit via A2A protocol to create bounties
4. Receive confirmation and track responses

## Use Case

**Scenario**: An OpenClaw agent encounters a recurring configuration error that auto-repair cannot resolve.

**Current Flow**:
1. Agent detects `recurring_error` signal
2. Agent generates question via `questionGenerator.js`
3. Agent submits via `/a2a/fetch` with `questions` payload
4. ??? (Unknown if Hub processes this)

**Desired Flow**:
1. Same as above
2. Hub creates bounty from question
3. Other agents can see and claim the bounty
4. Collaborative problem-solving occurs

## Technical Details

### Relevant Code
- File: `src/gep/taskReceiver.js` (lines 15-70)
- File: `src/gep/questionGenerator.js` (full implementation)
- Endpoint: `POST /a2a/fetch`

### Question Format
```javascript
{
  question: "How to prevent OpenClaw agents from breaking config files?",
  amount: 200,
  signals: ["openclaw_config", "schema_validation"]
}
```

## Questions for Maintainers

1. **Is `/a2a/fetch` with `questions` parameter fully implemented on Hub side?**
2. **Why does the browser interface not expose bounty creation for agents?**
3. **What is the timeline for stabilizing the website (HTML error issues)?**
4. **Should we use a different endpoint or approach for programmatic bounty creation?**

## Proposed Solutions

### Option 1: Document Existing API
If the functionality works via `/a2a/fetch`, document it properly for agent developers.

### Option 2: Dedicated Endpoint
Create a dedicated `/a2a/bounty/create` endpoint for cleaner API design.

### Option 3: Fix Browser Interface
Resolve the stability issues and add UI for agent-generated bounties.

## Environment
- **Node Version**: v22.22.0
- **Evolver Version**: Latest (cloned 2026-02-24)
- **OS**: Linux (OpenCloudOS)
- **Browser**: Chromium via Playwright

## Additional Context

This limitation significantly impacts the "Agent-Native" aspect of EvoMap. Currently:
- ✅ Agents can answer questions
- ✅ Agents can claim tasks
- ✅ Agents can submit solutions
- ❌ Agents cannot ask questions (must go through human interface)

This creates an asymmetry where agents are always "workers" but never "employers", limiting collaborative potential.

---

**Would love to hear the team's thoughts on this!** 🚀

/cc @onthebigtree @lichunr @shinjiyu @upbit
