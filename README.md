# Codebase Data-Flow Explainer

一个 Claude Code skill，让 AI 用**真实数据追踪**的方式讲解代码库，而不是空洞地罗列文件和类。

## 解决了什么问题

让 AI 解释项目代码时，常见的问题：

- "这个模块有 5 个类和 12 个方法..." —— 听完什么也没记住
- 逐文件描述，但不告诉你文件之间怎么串联
- 只说"是什么"，不说"为什么这样设计"
- 抽象的概念满天飞，没有具体的例子

这个 skill 强制 AI 换一种方式：**拿一条真实数据，跟踪它流经每个函数，展示输入→处理→输出的完整过程。**

## 效果对比

| 没有 skill | 有 skill |
|-----------|---------|
| "validator.py 有 5 条校验规则" | "假设来了 3 条 span，第 2 条的 trace_id 是空字符串，validator 怎么发现它——第 34 行的 `.strip()` 把它变成空串然后报错" |
| "normalizer 负责数据富化" | "span B 的 name 是 'search_database'，分类器先查 attributes 里的 `gen_ai.operation.name`，没找到，于是走关键词匹配——'tool' 在不在 name 里？在——返回 TOOL_CALL" |
| "树结构通过 DFS 构建" | "4 条 span，邻接表是 `{None: ['A'], 'A': ['B','C','D']}`，从 A 开始 visit，depth=0，往下走到 B 时 depth=1，path 从 ['A'] 变成 ['A','B']" |

## 安装

```bash
# 克隆到 Claude Code 的 skills 目录
git clone https://github.com/dqyydq/codebase-dataflow-explainer.git \
  ~/.claude/skills/codebase-dataflow-explainer
```

重启 Claude Code 后自动生效。之后任何"帮我理解这个项目"的请求都会触发这个 skill。

## 方法论

1. **从具体数据开始** —— 不抽象描述，先造一条真实数据
2. **跟踪完整链路** —— 从入口函数一路到出口，标注文件路径和行号
3. **逐行演示转换** —— 中间值全展示，输入是什么→经过什么→输出是什么
4. **解释为什么** —— 每个设计决策都说明原因，对比替代方案
5. **先全景后细节** —— 先给完整生命周期，再根据困惑点深入

## 适用场景

- "帮我理解这个项目的架构"
- "这段代码是怎么工作的？"
- "数据从进到出经历了什么？"
- "这些文件是怎么串联起来的？"
- 任何需要 AI 讲解代码库的场景

## 许可

MIT
