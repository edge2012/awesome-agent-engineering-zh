# awesome-agent-engineering-zh

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

给做过后端、想把 AI 接进业务的工程师。这里按工程问题选材料，帮你决定何时让模型选下一步、怎样证明它比现有方案好。这里不收录全量工具，也不按热度排名。赶着做选型，可以先读[反模式](anti-patterns.md)。

## 0. 先搞清楚 Agent 是什么 / 不是什么

能对话、能查库都不足以定义 Agent。看谁决定下一步。代码预定分支是工作流，模型根据执行结果反复选择动作才进入 Agent 范畴。

- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) — 区分流程与自主决策 / 架构师 / 先画分支再选型
- [Agentic AI](https://www.deeplearning.ai/courses/agentic-ai/) — 拆解迭代改进 / 初学者 / 先做单轮对照
- [AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/) — 看懂执行循环 / Python 开发者 / 手写一遍再用图
- [Function Calling and Data Extraction with LLMs](https://www.deeplearning.ai/short-courses/function-calling-and-data-extraction-with-llms/) — 提取结构化参数 / 接口开发者 / 抽取任务学到这里就够
- [中文] [Hello Agents](https://github.com/datawhalechina/hello-agents) — 补齐基础概念 / 自学者 / 优先读手写实现

## 1. 核心能力

### 规划：下一步由谁决定？

- [ReAct](https://arxiv.org/abs/2210.03629) — 根据观察改动作 / 检索开发者 / 结果影响下一步才值得循环
- [Plan-and-Solve](https://arxiv.org/abs/2305.04091) — 减少漏步 / 推理任务开发者 / 静态题先试一次规划
- [Tree of Thoughts](https://arxiv.org/abs/2305.10601) — 搜索多条解法 / 算法工程师 / 分支难评分就别展开
- [Reflexion](https://arxiv.org/abs/2303.11366) — 利用失败反馈 / 编程助手作者 / 测试结果比自评可靠
- [LATS](https://arxiv.org/abs/2310.04406) — 回溯试错 / 仿真开发者 / 不可撤销动作禁试探

### 记忆：哪些信息值得保留？

- [RAG](https://arxiv.org/abs/2005.11401) — 补外部知识 / 知识库团队 / 规章先检索原文
- [Lost in the Middle](https://arxiv.org/abs/2307.03172) — 排查长文漏读 / 调优者 / 先换证据位置复测
- [MemGPT](https://arxiv.org/abs/2310.08560) — 调入历史信息 / 长会话开发者 / 短任务用不上分层
- [LangMem](https://github.com/langchain-ai/langmem) — 跨会话记偏好 / 助手开发者 / 先设计删除入口
- [Letta](https://github.com/letta-ai/letta) — 管理持久状态 / 平台团队 / 订单事实仍查主库

### 工具调用：模型能碰哪些接口？

- [MCP 规范](https://modelcontextprotocol.io/specification/) — 统一接入 / 平台开发者 / 多客户端复用才划算
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) — 暴露函数 / Python 开发者 / 先封只读查询
- [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) — 接 JVM 服务 / Java 开发者 / 保留原有鉴权
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — 排查参数错误 / 联调人员 / 先绕开模型单测
- [MCP Servers](https://github.com/modelcontextprotocol/servers) — 找实现样例 / 集成团队 / 示例权限别照搬

### 多 Agent：拆开后能独立验收吗？

- [AutoGen](https://github.com/microsoft/autogen) — 实验角色对话 / 研究者 / 先限轮次
- [CrewAI](https://github.com/crewAIInc/crewAI) — 分派角色任务 / 原型团队 / 角色要有独立产物
- [LangGraph Supervisor](https://github.com/langchain-ai/langgraph-supervisor-py) — 集中派工 / 编排开发者 / 固定路由直接写分支
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) — 转交会话 / 客服团队 / 交接只传必要字段
- [Multi AI Agent Systems with crewAI](https://www.deeplearning.ai/short-courses/multi-ai-agent-systems-with-crewai/) — 练习分工 / 自学者 / 合并角色再比成本

### 评估：改完到底好在哪？

- [Ragas](https://github.com/explodinggradients/ragas) — 定位检索偏差 / RAG 团队 / 召回与回答分开测
- [AgentEvals](https://github.com/langchain-ai/agentevals) — 检查调用轨迹 / 测试工程师 / 等价路径别判错
- [Promptfoo](https://github.com/promptfoo/promptfoo) — 批量回归 / CI 维护者 / 先锁定高频失败样本
- [τ-bench](https://github.com/sierra-research/tau-bench) — 验证业务操作 / 客服团队 / 查终态比读话术准
- [SWE-bench](https://github.com/SWE-bench/SWE-bench) — 验证代码修复 / 研发团队 / 另测自家仓库

## 2. 框架与基础设施

### Harness（执行环境）

2026 年 harness 已经是一个独立的东西：同一个模型，换一层 harness，任务完成率和成本就不一样。

- [Agent Harness Engineering](https://www.deeplearning.ai/courses/agent-harness-engineering) — 用代码包住 LLM 的执行循环 / 入门 / 1 小时，讲清 loop、guardrails、memory
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) — 插件化 agent runtime（29 万星）/ 平台团队 / 换 harness 会改变完成率与成本
- [OpenWorker Harness SDK](https://github.com/andrewyng/openworker) — 现成的 harness SDK / 应用开发者 / 先跑通一个文件整理 agent
- [Deep Agents](https://github.com/langchain-ai/deepagents) — 搭建执行环境（harness） / 长任务开发者 / 先限制文件访问

### 框架

- [LangGraph](https://github.com/langchain-ai/langgraph) — 中断后恢复 / 长任务团队 / 单次调用无需建图
- [Spring AI](https://github.com/spring-projects/spring-ai) — 接入模型 / Spring 团队 / 保持事务边界
- [中文] [Dify](https://docs.dify.ai/zh-hans) — 联调知识库 / 产品团队 / 适合先验证问法
- [n8n](https://github.com/n8n-io/n8n) — 串接业务系统 / 自动化团队 / 固定流程优先用它
- [OpenHands](https://github.com/OpenHands/OpenHands) — 执行代码任务 / 研发平台 / 先隔离运行环境

## 3. 真实上线案例（非 demo）

- [Anthropic Research](https://www.anthropic.com/engineering/multi-agent-research-system) — 并行调研 / 搜索团队 / 子问题重叠会浪费预算
- [ChatGPT 深度研究](https://openai.com/index/introducing-deep-research/) — 汇总多源证据 / 研究产品团队 / 抽查引用能否支撑结论
- [Codex](https://openai.com/index/introducing-codex/) — 异步改仓库 / 研发团队 / 重点看测试如何交付
- [OpenAI 内部工程实践](https://openai.com/index/harness-engineering/) — 持续交付代码 / 技术负责人 / 把约束写成自动检查
- [Stripe Minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) — 无人值守编码 Agent / 平台团队 / 关键在隔离环境和验证流水线

## 4. 踩坑与反模式

上手前先读 [anti-patterns.md](anti-patterns.md)：8 个真实场景，每个写了「过度设计 → 更简单的做法 → 怎么验收」。先看它，能省掉大部分过度设计。

高频的几条：

- **查一条制度，却让模型四处调研** → 用 RAG，按版本筛选后引用原文
- **把审批规则写进提示词** → 规则交给状态机，模型只整理理由
- **把超时当成执行失败** → 先持久化申请号，按号查单
- **用多个角色反复读同一份材料** → 一次结构化抽取，代码校验必填项
- **根据「已为您办理」判断成功** → 查库断言，不看回复

## 5. 学习路径

- [中文] [Java 后端](roadmap.md#java) — 接存量服务 / JVM 团队 / 从只读接口开始
- [中文] [会 Python](roadmap.md#python) — 写执行循环 / 脚本开发者 / 先记录轨迹
- [中文] [零基础](roadmap.md#beginner) — 做首个流程 / 新人 / 先跑通无模型版本
- [中文] [共同练习](roadmap.md#exercise) — 选练手题 / 所有人 / 同题比较三种方案
- [中文] [上线验收](roadmap.md#release) — 判断能否放量 / 负责人 / 先演练失败

---

## 相关

- [buildlog](https://edge2012.github.io/buildlog/) — 实践记录：产品、工具与基础设施
