# UI & System Copy — 界面与系统文案

> 导出日期：2026-11-17  
> 来自蓝图内嵌 FText / 字符串字面量（非 DataTable）。回填需在对应 Blueprint / Widget 中手改。

## 首次说明 / 操作提示

**Source**: `Content/ThirdPerson/Blueprints/BP_ThirdPersonCharacter.uasset`

| ID | 原文 `[改]` | 修改稿 |
|---|---|---|
| IntroControls | WASD: move \| Mouse: look \| Space: jump \| E: examine / continue |  |
| IntroFindNotice | Find the glowing DEATH NOTICE board. |  |
| IntroJournalHint | Records and your interpretations stay in the journal at the upper left. |  |
| DialogueContinue | E - Continue (press once) |  |

## Journal 目标文案（随进度刷新）

**Source**: `Content/ThirdPerson/Blueprints/BP_ThirdPersonCharacter.uasset`（RefreshJournal）

| 状态 | 原文 `[改]` | 修改稿 |
|---|---|---|
| 开场 | Begin with the DEATH NOTICE. |  |
| 读过后 | CLAIM: you died at 20:42. Seek the PHOTO and RADIO above the floating routes. Other traces are optional. |  |
| 证据齐 | Bring your argument to The Guy. He waits beyond the east street. |  |
| 选择后 Leave | FINAL CHOICE: LEAVE. Your decision is recorded. |  |
| 选择后 Remain | FINAL CHOICE: REMAIN. Your decision is recorded. |  |
| 通用落款 | Recorded in your journal |  |
| 标签 | The Guy / Your answer |  |

## Evidence Journal Widget

**Source**: `Content/Inarchived/UI/WBP_EvidenceJournal.uasset`

| ID | 原文 `[改]` | 修改稿 |
|---|---|---|
| Empty | No evidence recorded. |  |
| Hint | Read the death notice. |  |
| Header | EVIDENCE / 0 |  |

## 证据反馈

**Source**: `Content/Inarchived/Blueprints/BP_Evidence.uasset`

| ID | 原文 `[改]` | 修改稿 |
|---|---|---|
| ProofToast | Proof recorded. |  |

## 无有效证明提示

**Source**: `Content/Inarchived/UI/WBP_NoProof.uasset`

| ID | 原文 `[改]` | 修改稿 |
|---|---|---|
| NoProof | NO VALID PROOF FOUND |  |

## The Guy — 选项 / 追问 / 终局文本

**Source**: `Content/Inarchived/Town/Blueprints/BP_TownQuestioner.uasset`

### 靠近后的提问提示

| ID | 原文 `[改]` | 修改稿 |
|---|---|---|
| AskPrompt | What do you ask the man who was already expecting you? |  |
| AskA | What kind of proof would you accept? |  |
| AskB | Where did the town get its story about me? |  |

### 追问回应（非 DataTable）

| ID | 原文 `[改]` | 修改稿 |
|---|---|---|
| ReplyProof | If I choose the standard, you will only prove you satisfy me. Read the notice, then bring the rooftop photograph and the radio above the north street. Tell me what YOU accept. |  |
| ReplyStory | The notice, photograph, and radio borrowed authority from one another. Follow the floating routes above the north streets. Keep their contradictions instead of replacing one story with another. |  |

### 最终选择

| ID | 原文 `[改]` | 修改稿 |
|---|---|---|
| FinalPrompt | The photograph and the voice cannot settle it for you. What will you choose? |  |
| ChoiceLeave | Leave. My choice does not need a certificate from this town. |  |
| ChoiceRemain | Remain. An uncertain world still contains things I care about. |  |
| ChoiceLeaveShort | Leave without certainty |  |
| EndingLeave | You choose departure without calling the outside more real. The record can describe that choice; it cannot make it for you. END / LEAVE. |  |
| EndingRemain | You remain without declaring the town true. Staying is your answer, not a verdict the archive gave you. END / REMAIN. |  |

## 地点指引一致性备忘

改稿时请统一这些地点说法（当前工程中并存）：

| 概念 | 现有说法 |
|---|---|
| 照片位置 | above the west floating steps / rooftop photograph / PHOTO above the floating routes |
| 收音机位置 | above the north arcade / radio above the north street / RADIO above the floating routes |
| The Guy 位置 | beyond the east street |
| 路线指引 | floating routes / floating routes above the north streets |

> 已知问题（handoff 文档）：Journal 仍可能写 “above the floating routes”；The Guy 台词可能仍写 “Follow the floating routes…”。改稿时一并统一。
