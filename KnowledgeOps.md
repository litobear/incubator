**“AI-ready documentation transformation”**。
目標不是「讓文件給人看」，而是 **讓 LLM / Agent 可以有效理解與操作**。

目前主流其實有 **5 種方法**，Skill 只是其中一種。

我先給您一個完整架構。

---

# 一、Skill / Tool-based 文檔（您提到的方法）

這是最近 **最熱門**的方法之一。

例如：

```
skills/
  deploy_service.md
  build_package.md
  debug_kubernetes.md
```

每個 skill 其實就是：

* 任務
* 前置條件
* 步驟
* command
* expected result

例如：

```
Skill: Deploy SupAuth

Inputs
- namespace
- image tag

Steps
1. helm upgrade ...
2. check rollout status
3. verify logs

Outputs
- deployment ready
```

AI 可以直接：

```
call_skill("deploy_supauth")
```

### 優點

* Agent 非常容易執行
* workflow 清晰
* 可自動化

### 缺點

* 只適合 **操作型文件**

---

# 二、Spec-driven 文件（工程團隊最強）

這是很多大型公司在用的方法。

例如：

```
spec/
  synotelecommand
    spec.md
    invariants.md
    state_machine.md
```

結構化描述：

```
Component: SynoTelecommandService

States
- Init
- Running
- ShutdownRequested
- ShutdownComplete

Transitions
Init -> Running
Running -> ShutdownRequested
ShutdownRequested -> ShutdownComplete

Invariants
- dispatch_queue never empty when running
```

### 優點

AI 可以：

* reasoning
* verify code
* generate test

### 適合

工程文件
architecture

---

# 三、Structured Markdown（最實用）

把文件統一成：

```
## Context
## Problem
## Solution
## Interfaces
## Examples
## Edge Cases
```

例如：

```
## API

POST /command

### Request

{
  "cmd": "ls"
}

### Response

{
  "status": "ok"
}
```

LLM 非常容易理解。

---

# 四、AI-friendly metadata

很多文件最大問題是：

> AI 不知道這文件在幹嘛

解法是 **metadata header**

例如：

```
---
title: Synotelecommand Run Loop
component: telecommand
type: architecture
owner: quickconnect-team
tags: grpc, reactor, command-stream
---
```

LLM 可以：

* 搜尋
* 建立 knowledge graph

---

# 五、Knowledge Graph（最強但較重）

把文件轉成：

```
Entity:
  SynotelecommandService

DependsOn:
  gRPC
  CommandWorker

Produces:
  CommandResponse
```

這樣 AI 可以推理：

```
Service A depends on B
B changed -> impact A
```

很多公司用：

* Neo4j
* GraphRAG

---

# 六、公司導入 AI 文檔最佳架構

如果是工程公司，我建議：

```
docs/
  skills/
  specs/
  architecture/
  runbooks/
  apis/
```

例如：

```
docs
 ├─ skills
 │   └─ deploy_supauth.md
 │
 ├─ specs
 │   └─ synotelecommand
 │        └─ spec.md
 │
 ├─ architecture
 │   └─ telecommand_fsm.md
 │
 ├─ runbooks
 │   └─ production_incident.md
 │
 └─ apis
     └─ telecommand_api.md
```

---

# 七、真正成功的關鍵

其實不是格式。

而是 **一條規則**：

> 文件必須能回答 AI 三件事

1️⃣ **這是什麼**

```
component
purpose
```

2️⃣ **怎麼用**

```
examples
commands
```

3️⃣ **會發生什麼**

```
state machine
error
```

---

# 八、AI 最不喜歡的文件

公司通常都有：

* Confluence 長文章
* PPT
* 雜亂 Wiki
* email

AI 解析效率極低。

---

# 九、2025–2026 最流行做法

目前最流行的其實是：

```
Skill + Spec + Runbook
```

三層結構：

```
Skill  -> 操作
Spec   -> 設計
Runbook -> 故障處理
```

---

# 十、Synology 這種工程團隊其實很適合

像您在做的：

* telecommand
* gRPC reactor
* FSM
* worker queue

其實 **Spec + Skill** 非常適合。

例如：

```
spec/synotelecommand.md
skills/restart_telecommand.md
skills/trace_command.md
```

Cursor / Claude / GPT 都會很強。

---

# 十一、如果是我幫公司設計 AI 文檔系統

我會導入：

```
OpenSpec
```

這種格式：

```
proposal.md
spec.md
tests.md
```

AI 非常容易：

* review
* generate code
* verify invariants

---

江先生，如果您願意，我可以再告訴您一個 **目前 Google / Anthropic / OpenAI 內部很推的一種方法**：

叫做

**"Executable Documentation"**

這其實會讓 AI 寫 code 的能力 **提升 3–5 倍**。

---

# 十二、Executable Documentation（可執行文件）

Executable docs 的核心不是「寫得更漂亮」，而是：

> 文件本身就是可被機器驗證、可被 Agent 直接執行、可持續回歸測試的知識單位。

## 12.1 核心概念

傳統文件：
- 描述「應該怎麼做」
- 但不保證真的做得到

Executable docs：
- 每個關鍵步驟都可執行（command / script / API call）
- 每個預期結果可驗證（assertion / snapshot / contract）
- 文件更新時可自動跑 CI 驗證「文件仍然有效」

## 12.2 最小結構（建議）

```md
# Restart Telecommand Service

## Preconditions
- kubectl context = prod-cluster
- namespace exists

## Steps (Executable)
1. `kubectl -n $NS rollout restart deploy/telecommand`
2. `kubectl -n $NS rollout status deploy/telecommand --timeout=120s`

## Assertions
- Pod Ready == true
- Error rate < 1%

## Rollback
- `kubectl -n $NS rollout undo deploy/telecommand`
```

## 12.3 為什麼對 AI 特別有效

LLM/Agent 最怕的是「語意正確、實際失效」的文件。  
Executable docs 直接把語意與執行綁在一起，讓 AI 可以：

1. 先讀規則
2. 再執行步驟
3. 最後驗證結果

也就是把「理解 → 行動 → 驗證」形成閉環。

## 12.4 與 Skill / Spec / Runbook 的關係

- Skill：偏任務操作（怎麼做）
- Spec：偏設計約束（為什麼這樣做）
- Runbook：偏故障處理（出事怎麼救）
- **Executable docs**：把以上三者關鍵段落都變成可驗證、可執行

可以把它視為一個「能力增強層」。

## 12.5 導入方式（低風險版本）

先從高價值、低風險文檔開始：

1. 部署流程（deploy）
2. 健康檢查（health-check）
3. 常見故障排除（incident runbook）

每份文件至少補三件事：
- command
- expected output
- failure handling

## 12.6 CI 檢查建議

在 CI 加一條流水線：

- 抽取 docs 裡的 executable block
- 在測試環境跑一次
- 失敗就阻擋 merge

這可以有效避免「文件過時但沒人知道」。

## 12.7 成熟度分級（可對管理層說明）

- L1：可讀文件（Readable docs）
- L2：結構化文件（Structured docs）
- L3：可執行文件（Executable docs）
- L4：可觀測文件（Executable + metrics + SLO）

目標不是一步到 L4，而是先把最痛的流程升級到 L3。

## 12.8 一句話總結

> Executable Documentation = 把「知識」變成「可運行資產」。

對工程團隊而言，這不只是文檔優化，而是把維運成功率、交接效率、AI 協作能力一起提升。
