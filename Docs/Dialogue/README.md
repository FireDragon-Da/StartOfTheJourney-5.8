# Dialogue Copy — 对话文案稿

> 导出日期：2026-11-17（旧版归档）  
> **V2.1 现行台词**：以 `Docs/Unarchived_Narrative_Design_V2.1.md` 为准；实现导出见 `Docs/Narrative-V2/`。本目录为改写前备份对照。  
> 来源：`Content/Inarchived/Dialogue/DT_*.uasset` + 角色/UI 蓝图内嵌文案  
> 用途：方便直接改写文案；改完后需回填到对应 DataTable / Blueprint。

## 使用说明

- 每个对话一段一个文件；`Speaker` / `Line` 对应 DataTable 的 `SpeakerText` / `LinearText`。
- **改文案请直接改本目录 Markdown**；标注 `[改]` 的字段是玩家可见文本。
- 回填路径写在各文件顶部的 `Source Asset`。
- UI / Journal / The Guy 选项文案见 [`00-UI-and-System-Copy.md`](00-UI-and-System-Copy.md) 与 [`99-All-Dialogue-Full.md`](99-All-Dialogue-Full.md)。

## 目录

| # | 文案 | 角色 | 文件 |
|---|---|---|---|
| 01 | Death Notice（死亡公告） | 主线开场 / 引导证物 | [01-DeathNotice.md](01-DeathNotice.md) |
| 02 | Photograph（照片） | 唯一证据之一 | [02-Photograph.md](02-Photograph.md) |
| 03 | Radio（收音机） | 唯一证据之一 | [03-Radio.md](03-Radio.md) |
| 04 | Carbon Register（复写登记） | 可选痕迹 | [04-CarbonRegister.md](04-CarbonRegister.md) |
| 05 | Changed Street（改名街道） | 可选痕迹 | [05-ChangedStreet.md](05-ChangedStreet.md) |
| 06 | Departure Ticket（出发车票） | 可选痕迹 | [06-DepartureTicket.md](06-DepartureTicket.md) |
| 07 | Empty Seat（空座位） | 可选痕迹 | [07-EmptySeat.md](07-EmptySeat.md) |
| 08 | Fresh Footprints（新鲜脚印） | 可选痕迹 | [08-FreshFootprints.md](08-FreshFootprints.md) |
| 09 | Stopped Watch（停住的表） | 可选痕迹 | [09-StoppedWatch.md](09-StoppedWatch.md) |
| 10 | Unsent Letter（未寄出的信） | 可选痕迹 | [10-UnsentLetter.md](10-UnsentLetter.md) |
| 11 | Worn Key（磨损的钥匙） | 可选痕迹 | [11-WornKey.md](11-WornKey.md) |
| 12 | The Guy — Redirect（证据不足） | NPC 门槛对话 | [12-GuyRedirect.md](12-GuyRedirect.md) |
| 13 | The Guy — Ending（终局前） | NPC 终局对话 | [13-GuyEnding.md](13-GuyEnding.md) |
| 14 | The Guy — After Choice（选择之后） | NPC 收束 | [14-GuyAfterChoice.md](14-GuyAfterChoice.md) |

## 其他文案

| 文案 | 文件 |
|---|---|
| UI / Journal / The Guy 选项与系统提示 | [00-UI-and-System-Copy.md](00-UI-and-System-Copy.md) |
| 全对话合集（通读） | [99-All-Dialogue-Full.md](99-All-Dialogue-Full.md) |
