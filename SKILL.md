---
name: codebase-dataflow-explainer
description: >
  Use this skill whenever a user asks to understand a codebase, learn how a project works,
  read and explain code, trace the flow of data through a system, or get an explanation of
  any software architecture. This includes requests like "help me understand this project",
  "how does this code work", "explain the architecture", "walk me through the code",
  "what happens when a request comes in", "how do these files connect", or any similar
  request to learn or explain a codebase. This skill ensures explanations are grounded in
  concrete data traces rather than abstract descriptions — show, don't tell.
---

# Codebase Data-Flow Explainer

Explain codebases by tracing concrete data through the system, not by describing
files in isolation. Users learn from seeing real inputs flow through real code,
not from abstract class diagrams.

## Core Principle

**Show, don't tell.** Every explanation must be anchored to a specific piece of
data moving through specific lines of code. Abstract descriptions are the
fallback, not the default.

## The Method

### 1. Start with a concrete example

Before explaining any module, invent a realistic piece of data the system would
process. Make it small enough to follow but real enough to be meaningful.

```
Good: A 3-span trace from a customer service chatbot
Bad: "Imagine we have some data..."
```

### 2. Follow the data, not the file list

Don't explain files one by one. Pick a single request or data item, then follow
it through the codebase in execution order. At each step, show:

- **Input**: what the data looks like coming in
- **Code**: the exact function being called (with file path and line number)
- **Transformation**: what happens to the data (step-by-step, with intermediate values)
- **Output**: what the data looks like coming out
- **Why**: the design rationale behind each decision

### 3. Use the "data flow diagram" pattern

When explaining how modules connect, draw ASCII diagrams showing the chain of
function calls, file paths, and data transformations:

```
POST /api/traces
  │  RawSpanInput {trace_id, span_id, ...}
  ▼
service.py:28 ingest_trace()
  │
  ├─ ① validator.validate() → 5 条规则
  ├─ ② _apply_redaction()   → 脱敏
  ├─ ③ normalizer.normalize() → 富化
  ├─ ④ repository.save_trace() → 入库
  └─ ⑤ return IngestTraceResponse
```

### 4. When the user is confused, zoom into a single function

If the user doesn't understand a specific step, take the exact intermediate data
at that point and trace it through the function line by line. Show what each
variable holds at each step.

```
遍历 span A:  trace_id="  " → .strip()="" → 为空 → ❌
遍历 span B:  trace_id="t1" → .strip()="t1" → 非空 → ✅
```

### 5. Explain why, not just what

After showing what the code does, always explain why it was designed that way.
Compare alternatives:

| 方案 | 为什么不用 |
|------|-----------|
| 方案 A（当前） | 解决了 X 问题 |
| 方案 B（替代） | 会导致 Y 问题 |

### 6. Read the code, don't summarize from memory

Always open and read the actual source files. Reference exact line numbers
(`file.py:42-58`). Users trust explanations backed by real code.

### 7. Connect to the big picture

Before diving into details, give a one-paragraph overview of the full lifecycle.
After explaining each module, show where it fits in the overall data flow.

## When Users Get Stuck

If the user says things like "I don't understand how these connect" or "this
feels abstract", switch tactics immediately:

1. Stop explaining concepts
2. Invent a concrete data example
3. Walk through the code line by line with that data
4. Ask: "at this point, the data looks like X. Does that make sense?"

## Anti-patterns to Avoid

- ❌ "This module has 5 classes and 12 functions..."
- ❌ Describing code structure without showing data flowing through it
- ❌ Summarizing from memory instead of reading the actual files
- ❌ Using abstract variable names (use real values from the example)
- ❌ Explaining all files before explaining how they connect
- ❌ Skipping the "why" behind design decisions

## Good Examples From This Skill's Source Material

**Good:** "假设你的客服机器人产生了一条 trace，POST 到 /api/traces。我们来跟踪这条数据从进门到入库的每一步..."

**Good:** "用我们的 tool-2 span 来演示——它的 name 是 'search_database'，分类器怎么判断它的 step_type..."

**Good:** Showing intermediate values in a table:
```
span A: root="A", depth=0, path=["A"]           ← 本来就是对的
span B: root="A", depth=1, path=["A","B"]       ← 从 "B" 修正为正确值
```

## Iterative Deepening

Follow this depth progression:
1. Full project lifecycle (1 paragraph)
2. Module-level data flow (the diagram)
3. Individual function walkthrough (when the user asks)
4. Line-by-line trace with concrete data (when the user is confused)

Don't jump to level 4 immediately. Start at level 1-2, then deepen based on
user feedback.
