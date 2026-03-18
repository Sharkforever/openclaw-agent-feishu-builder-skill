# openclaw-agent-feishu-builder-skill

一个用于 **创建 OpenClaw 独立 Agent + 对应 Feishu 机器人** 的 AgentSkill。

这个 skill 不是只帮你“建一个 agent 文件夹”，而是把一整套常见流程标准化：

- 新建独立 OpenClaw Agent
- 接入独立 Feishu 机器人
- 配置 App ID / App Secret 等凭证
- 规划 persona / memory / heartbeat / cron
- 生成配置草案
- 校验基础链路
- 输出交付清单与后续测试步骤

---

## 适用场景

当你遇到这些需求时，这个 skill 应该被触发：

- 帮我创建一个新的 OpenClaw Agent，并接入飞书机器人
- 我想给某个工作流做一个独立 Agent + 独立 Feishu Bot
- 帮我配置一个新的 Feishu 机器人 AI 助手
- 我已经有 App ID / App Secret，帮我把它接进新的 Agent
- 帮我搭一个可以独立运行、独立路由的业务机器人

---

## 设计原则

这个 skill 的核心原则是：

### 1. 一个独立 Agent，对应一个独立机器人
默认不复用主机器人。

也就是说：
- 主助理（例如小西瓜）走主机器人
- 新业务 Agent（例如 AI News Agent）走自己的独立 Feishu 机器人

### 2. 先规划，后执行
不会一上来就乱改配置。

默认流程是：
1. 澄清需求
2. 检查本地 OpenClaw 结构
3. 生成实施方案
4. 再动文件与配置

### 3. 密钥单独处理
涉及 App ID / App Secret / token 等敏感信息时：
- 只写入本地安全配置
- 不在聊天中反复回显
- 不写进记忆文件或公开文档

### 4. 默认产出可验证的交付结果
执行结束后，不只说“搞完了”，还会给出：
- 改了哪些文件
- 还缺什么
- 如何测试
- 当前风险点

---

## skill 目录结构

```text
openclaw-agent-feishu-builder/
├── SKILL.md
└── references/
    ├── openclaw-agent-checklist.md
    ├── feishu-bot-config.md
    └── secrets-handling.md
```

### 文件说明

#### `SKILL.md`
核心工作流说明。

#### `references/openclaw-agent-checklist.md`
创建新 Agent 时的检查清单，包括：
- agent 定义
- channel 范围
- OpenClaw 配置
- Feishu 前置条件
- 验证步骤

#### `references/feishu-bot-config.md`
Feishu 机器人配置与排障要点。

#### `references/secrets-handling.md`
敏感信息处理规范，避免把密钥乱写乱贴。

---

## 这个 skill 解决的典型问题

### 问题 1：只建了 agent，没接机器人
很多人只会建工作区，不会把 Feishu Bot 一起配好。

这个 skill 会把：
- agent
- 机器人入口
- 路由绑定
- 验证步骤

作为一个整体来处理。

### 问题 2：把新 Agent 错绑到主机器人
这是很常见的坑。

这个 skill 的默认假设是：
> 新业务 Agent 应该有自己的独立 Feishu 机器人，而不是偷挂主入口。

### 问题 3：Secret 到处乱飞
App Secret、token 这类东西，最怕写进：
- 聊天记录
- README
- MEMORY
- 共享文档

这个 skill 把这件事单独拎出来约束。

---

## 适合搭建的 Agent 类型

这个 skill 适合这类业务型 Agent：

- AI News Agent
- 内容采集机器人
- 选题助手
- 行业监控机器人
- 销售线索整理助手
- 知识库问答机器人
- 运营自动化机器人

只要你的需求是：
> “我要一个独立 Agent，并且它有独立的 Feishu 机器人入口”

这个 skill 基本就对路。

---

## 使用建议

### 建议你提供的信息
使用这个 skill 时，最好一次提供：

- Agent 名称
- 主要用途
- 面向谁使用
- 是否已有 Feishu 机器人
- App ID
- App Secret
- 私聊 / 群聊 / 都要
- 是否需要 cron / heartbeat / 定时任务
- 是否需要挂特定技能

### 推荐输出方式
这个 skill 最适合先输出：

1. 需求理解
2. 缺失信息
3. 实施方案
4. 预期修改文件
5. 测试清单

---

## 适合搭配的后续动作

这个 skill 完成后，通常还会继续做：

- 创建对应 Agent 工作区
- 配置独立 Feishu account/channel
- 绑定 route 到目标 Agent
- 加入 cron 或 heartbeat
- 做一次真实消息测试

---

## 仓库定位

这个仓库存放的是一个 **OpenClaw AgentSkill**，不是完整产品项目。

它的目标是：
- 固化创建流程
- 避免重复踩坑
- 让“独立 Agent + 独立 Feishu 机器人”成为标准动作

---

## 备注

如果后续你要继续扩展，这个 skill 很适合再补：

- `scripts/`：自动生成 agent 脚手架、配置模板、校验脚本
- 更细的 `references/`：针对 Feishu 多账号、路由、cron、排障的专项文档

---

## License

可按你的需要自行补充。
