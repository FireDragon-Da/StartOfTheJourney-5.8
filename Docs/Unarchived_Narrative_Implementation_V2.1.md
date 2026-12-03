# UNARCHIVED

## Narrative Overhaul Implementation V2.1 \| Author-confirmed direction \| Unreal / Cursor / Codex handoff

# 0\. 执行目标

以新版 Narrative Design & Dialogue V2.1 为唯一新台词规范。实际改造现有 Unreal 项目中的叙事、引导、对话条件与终局。先完成可玩的最小闭环及小车站/出口，再考虑额外演出。不能只给实施建议，也不要为了体现新剧本而重构所有 Blueprint。

剧情文档：https\://docs.google.com/document/d/1pGl8VdptV6jYiO\_sJn-9ZDmcwWJfM3PGLCfITQ2Wl-0/edit

旧版全量导出：99-All-Dialogue-Full.md（2026-11-17）。原文件及旧 DataTables 应保留版本备份。脚本里的英文为拟实装台词；中文说明、方括号舞台说明、内部标签不得直接显示给玩家。V2.1 已确认匿名赴约、身份伏笔与结局演出、双正式结局及小车站/出口。不得擅自扩建为大型场景、揭晓世界观或推送。

# 1\. 已知基线与预检

GitHub 仓库 FireDragon-Da/StartOfTheJourney-5.8，当前可见最近提交 25ca3020c11208f063f20ddaaeb4506a7d98f989（2026-11-12）：五条壁挂建筑跑酷路线替代浮空平台，JumpZVelocity 600、AirControl 0.45，黄昏灯光等。该提交不是本地最新状态的保证。

https\://github.com/FireDragon-Da/StartOfTheJourney-5.8/commit/25ca3020c11208f063f20ddaaeb4506a7d98f989

Production Journal 的 11/12 记录已有一次脚本控制下的自然移动、核心证据和 END / LEAVE 的验证，但最终灯光改动后未确认全流程；11/17 真实试玩反馈：视觉引导改善，文案过度晦涩，跑酷偏苛刻，靠墙跳跃被弹回、相机 culling / 灵敏度和动画有问题，部分阴影偏暗。勿将反馈写成已修复。

https\://docs.google.com/document/d/1Utr5ccv5NC9HCm2NgRGDFFgeYQBoBt1qhgIuWpJBIUc/edit?tab=t.ffpw5rhqtuey

开始前检查实际项目根目录、Unreal 版本、当前分支、本地未提交内容和实际可用编辑手段。备份关卡、对话表、导出原始行名与结构，保留外部引用；不能使用会覆盖未提交内容的 reset、checkout 或重新生成项目操作。

核查当前关卡 Lvl\_TownBlock、Content/Inarchived/Dialogue/ 下 DT\_\*、实际数据结构、引用行名及调用者。旧导出列出了 DT\_DeathNotice / DT\_Photograph / DT\_Radio / DT\_CarbonRegister / DT\_ChangedStreet / DT\_DepartureTicket / DT\_EmptySeat / DT\_FreshFootprints / DT\_StoppedWatch / DT\_UnsentLetter / DT\_WornKey / DT\_GuyRedirect / DT\_GuyEnding / DT\_GuyAfterChoice。实际路径与命名以本地为准；不要因为大小写或 Unarchived / Inarchived 差异创建重复资源。

检查 BP\_TownRecord、BP\_PrototypeProgressManager、BP\_TownQuestioner、WBP\_DialogueLinear、WBP\_EvidenceJournal、BP\_ThirdPersonCharacter、现有目标 HUD 与输入 IA\_Interact。确认当前注册逻辑是依据证物 ID 还是计数，是否已存在 choices、对话完成回调、重复阅读、单次触发与 ending flag。

导出当前实现清单：真实资产路径、Dialogue Row Struct 字段、行名、证物 ID、触发器、目标文本、已有结束条件。确认可通过现有编辑脚本或 Unreal Editor API 正确保存 DataTable / Blueprint；不要直接二进制 patch .uasset。若工具不能完成蓝图修改，优先完成安全的文本改造和导出，列出剩余具体操作。

# 2\. Scope / P0 P1 P2

## P0 \| 必须完成

替换 11 种物件及 The Guy 的旧文案，复用现有 DataTable 与对话推进。明确说话人：物件/录音提供信息，Player 为独白，The Guy 为对话。以死亡公告建立目标；照片与录音均为核心，各自两种解释，不改变门槛。移除旧哲学总结、浮空路线提示、旧“被给剧本”录音和旧照片底片日期。保证所有核心路径实际可达。

最小 NPC 状态：公告前提示、公告后初见、无核心/缺照片/缺录音、双核心后的终局对话、车站会合、选择后。更新 HUD / 交互文本；双核心不自动结束。P0 新增简单小车站或城镇出口，车票放置于该处；G3 完成后 The Guy 切换至终幕站位。Leave 与 Stay 均正式结束。两个结局共享短暂的空座镜头暗示 The Guy 身份，不能仅用 NPC 对话框替代整个终幕空间。

P0 即使不收集任何可选证物，也能理解故事并完成。允许提前接触 NPC、先找到任一证物、重复阅读，不软锁。

## P1 \| 时间允许

可选物件独立 Journal 条目、一次性 The Guy banter、Records / Memories 分类、Interpretation 单独显示、首段跑酷周边布置少量低门槛生活物件。改善第一段楼梯引导、墙体碰撞、落点可读性。声音反馈和 Radio static 若已有音频系统可复用则做，不要求新配音。最终卡片可复用现有 END UI。

## P2 \| 不默认实施

完整列车过场、大型独立车站关卡、复杂消失特效、NPC 跟随 AI、真正动态时钟、车票库存机制、分支地图、全面 UI 重做、真实人名生成、全程配音。需要设计者确认或已有低成本支持才做。小车站/出口与简短空座演出已纳入 P0，不属于 P2。禁止把理性外化变成一个需要解锁的真相结局。

# 3\. 状态与流程规范

以下字段名只是逻辑概念，不是实际现存变量。尽可能复用现有存储，不重复建管理器。

NoticeRead（首次读完公告）

GuyMet（完成初见；不作为找证物前的硬门槛）

CoreEvidenceIds（集合，包含现有 PhotoAfterDeath、WitnessRecording，若实际命名不同则保留真实 ID）

OptionalTraceIds（可选痕迹，不计入核心）

Interpretations（每个核心 ID 的解释；两种皆有效，无正确答案）

EndingConversationSeen（双核心后的镇内 G3 对话完成；开放车站终幕、切换 The Guy 站位）

StationEndingSeen（车站会合短对话已播；只在首次符合条件时播放）

EndingSequencePlaying（终幕锁，防止重复触发；按实际系统命名）

EndingChoice（Unset / Leave / Stay，保存玩家明确选择）

PrototypeComplete（仅在玩家确认最终选择并完成必要结局反馈后置为 true）

主流程：Spawn → Death Notice → The Guy / core investigation（Photograph、Radio 顺序自由）→ The Guy 双核心 G3 → 前往小车站/出口 → G4 会合 / Departure Ticket / final choice → 共享空座暗示 → END / LEAVE 或 END / STAY。

状态优先级：若 PrototypeComplete，则保持 END 状态；若 EndingSequencePlaying，则禁止重复触发；若未读公告，则提示公告（已取得的证物保留）；公告后若未初见，先播 G0 并根据实际证物状态提供缺失目标；若双核心完成但未完成 G3，则允许 G3；若已完成 G3，则 The Guy 位于车站，引导玩家先完成会合再查看车票并选择；否则根据缺失证物显示 G1/G2P/G2R。

初见时已双核心：G0 后允许立即继续 G3；初见时已有单件：G0 不重复要求已经拿到的物件。不得通过访问 NPC 的次数解锁剧情。

如果玩家先拿证物再读公告，不删除已注册 ID；Photograph 和 Radio 的早期对话使用无死亡时间比较版本，读公告后可补充比较。最小实现如果必须先阅读公告才能正式注册，则早期允许查看，清楚提示何处继续，不吞掉进度，也不能造成必须重复难跳路线的软锁；优先实现直接注册。

可选证物均不触发 ending；8 件旧 optional 中 Departure Ticket 改为终局，剩下七件可选。若旧表已有 Ticket evidence ID，迁移时从核心判定中排除，并确保提前读车票不会触发结局。禁止以总证物 count \>= 2 作为核心条件；必须明确两个核心 ID 都在集合中。

# 4\. DataTable 改造

以剧情文档第 4 节和第 5 节为逐行文本来源；不从原稿复制哲学总结。保持所有已引用 asset path、行名和 choice 跳转，除非有明确迁移映射与验证。新增行优于改坏旧引用；必要时新建专用状态表但保留现有 NPC 数据指针的有效性。

映射：

DT\_DeathNotice → 公告与申诉悖论、Player 吐槽、指向 The Guy。

DT\_Photograph → 20:46 标注 vs 20:42 钟面；解释 A/B；两条均注册 PhotoAfterDeath。

DT\_Radio → 20:43 外套目击、没见脸；录音与主角错位；解释 A/B；两条均注册 WitnessRecording。

DT\_StoppedWatch / DT\_WornKey / DT\_UnsentLetter / DT\_EmptySeat → 生活记忆，轻松且少量沉默，不需要全部是超自然异常。

DT\_ChangedStreet / DT\_CarbonRegister / DT\_FreshFootprints → 环境与记录异常，不解说真相。

DT\_DepartureTicket → 小车站早期观察 / G4 会合后的终局选择内容分开。

DT\_GuyRedirect → 可扩展为 pre-notice / G0 / G1 / G2P / G2R。保持逻辑与证物状态匹配。

DT\_GuyEnding → G3，完成后引导去车站并开放 G4；G4 会合和车票对话可通过现有 DataTable 新行或专用表实现。

DT\_GuyAfterChoice → Leave / Stay 收束台词及共享空座镜头触发，结束反馈与选择一致。

实现注意：

每个说话人切换清晰，最好用现有 Speaker / Title 字段。若 Struct 没有 Speaker，使用 “Player”, “The Guy”, “Recording”, “Notice”, “Letter” 等现有显示机制，不为一个标签大改 UI。

方括号内容为条件或演出说明，不能显示。若没有姓名系统，沿用当前的主角姓名表现；将技术占位符替换为真实现有文本。若无照片图像/钟面，明确使用可读的照片描述；若模型与脚本信息冲突，修正模型贴图或文字，不凭空新增玩家无法看到的交互。

每次显示 1–2 句，允许主动推进；不自动一闪而过。没有语音时 Radio 文本依然完整。短停顿可通过一页文本或现有节奏实现，不强制等待。

核心 evidence 注册时机为玩家完成解释选择。选择后去重；重读不增加数量。若允许修改解释，必须有明确交互，不在重复进入时自动覆盖。两种解释不会改变 ending eligibility。

# 5\. The Guy 的条件对话

NPC 是可回访叙事 Hub，而不是只在结束时提供长篇讲解。保留现有 E interaction 和 proximity wave，不新增自动打断玩家的长对话。

调用前根据当前状态选择正确段落。优先主线提示；如果时间允许，开放一个轻量的 “Talk about something I found” 选项或在重复交互后选择尚未播放的可选 banter。每个 banter 根据对应 trace ID 触发一次，不能因缺失证物说出未发生的记忆。手表未读公告时使用备用台词。Seat \+ Key 合并吐槽只在两件都被查看后出现。没有实现 banter 系统时，将用户的荒诞主义语气锚点直接放入一个普通证物短独白（一次性），优先不引入菜单和复杂对话树。

G3 必须独立可读，不假设收集手表、钥匙、信件。只有对应可选记录存在时才能插入其台词。G3 回顾本次探索经历，不直接说玩家证明了现实真实。The Guy 不说“正确选择”“终于理解了”“你现在证明了自己”。G3 后切换至车站站位：在不可见时移动同一 NPC 或禁用旧位置并启用唯一终幕 NPC，保持同一状态记录，不出现两个 The Guy。不用跟随 AI。

# 6\. Journal 和 HUD

优先修改内容，而非大规模 UI 重构。Record \= 外部信息；Interpretation \= 玩家判断；Memory \= 主角记忆；Trace \= 世界异常。若现有 UI 只有一列，用文本前缀 \[Record\] / \[Memory\] / \[Trace\] 及 My interpretation 字段。每条核心摘要明确写出冲突的两个信息，不把判断当事实。可选条目不显示为“必须收集的剩余任务”。

状态目标文案（示例，实际位置校准后调整）：

Spawn: Find your way to the station. 新增车站/出口后必须真实可达，且开场路线上能发现公告；如果玩家先抵达车站，则早期车票提示返回调查，保留证物进度。

Notice: Read the notice.

Notice read: Talk to the Guy.

Missing both: Investigate the photograph and the radio.

Missing photo: Investigate the photograph.

Missing radio: Investigate the radio.

Both found: Talk to the Guy.

Ending conversation complete: Go to the station.

At the station: Talk to the Guy. / Examine the departure ticket.

After ticket: Choose what to do next.

Completed: END / LEAVE 或 END / STAY，反馈等价。

每个目标优先只显示当前可行动事项；不恢复旧版巨大浮空箭头，不使用旧 floating platform 路线术语。方向文字与真实 Actor 位置核实，不能假设地图方位。

# 7\. Level Design / 演出

保留 11/12 的五条建筑化路线、暖黄昏 \+ 冷色证物视觉对比和当前灯光系统。叙事迭代不要求大改色彩、移动整个城镇或重做天气。

优先调整可选生活痕迹的位置，使玩家无需完成高难跳跃即可碰到至少一件。若移动物件，记录 Actor transform、碰撞、交互半径、实际路线与截图。核心照片 / 收音机仍位于既有主要探索路线，除非明确证明路线不可达；不增加强制支线。

新增小车站或城镇出口，优先连接 Lvl\_TownBlock 的现有步行街道边缘，使用既有墙、地面、长椅、站牌和暖色灯光。最小资产：可识别入口、短步行路径、站牌、长椅、车票交互点、出口方向及返回城镇方向。无列车、无新地图也可完成。不要在终幕强制高难跑酷。20:50 赴约仅作叙事，不设真实计时；赴约对象始终不现身或被解释。

终幕演出：两种选择确认后先播对应短收束台词，再由玩家朝出口/城镇的方向转身或使用固定镜头表现方向，切回长椅旁原 NPC 站位。仅在镜头离开 NPC 后隐藏 The Guy，再展示空座和暖光，停留约 2–4 秒作为可调初值，自然淡出至共享 End UI。无需消散特效或复杂 Sequencer；简单 CameraActor / SetViewTargetWithBlend \+ 隐藏 Actor \+ Fade 即可（具体 API 与现有项目匹配）。不在转身镜头里硬闪现或恐怖音效，不让玩家失去控制后无法结束；如不能做完整序列，使用最小固定机位、遮挡后隐藏及淡出实现同样暗示。

与 11/17 反馈相关的优先修复：第一段楼梯入口、靠墙跳跃被推回、平台间卡住、相机 culling、鼠标灵敏度。先复现再调，保留已有移动参数作为基准；不未经测试改变全局速度和跳跃。照明只在过暗影响可读性处调整，避免用暗部遮挡落点。

# 8\. 终局与交互约束

Leave / Stay 同等有效，均正式结束本轮游戏。Stay 表达主角愿意在镇内度过更多时间，但不继续自由探索、不要求补收证据或重复选择；Leave 表达前往未知，不要求真实列车。两种选择均记录玩家决定、播放等价时长和反馈的共享终幕、显示 END / LEAVE 或 END / STAY，回到既有结束/重开流程。不改变公告，不判定正确答案。

车票提前查看：提供可见信息，提示之后回来，不消耗/注册核心进度，不提前弹出最终选项。G3 后在车站完成 G4 会合再允许最终选择；可用车票交互自动衔接会合而不要求重复按 E。最终触发时检查条件，防止重复设置或反复弹出。The Guy 不作价值判断。两种结局都保留死亡公告，不生成“撤销死亡记录”的剧情。

# 9\. 测试矩阵与验收

A. 新开档 → 公告 → Guy → Photo(A) → Radio(A) → Guy → 车站 → G4 / 车票 → Leave → 空座演出 → END / LEAVE；从出生点正常移动，核心计数 2，完整结束。

B. 新开档 → 公告 → Guy → Radio(B) → Photo(B) → Guy → 车站 → G4 / 车票 → Stay → 空座演出 → END / STAY；顺序自由、无失败标签、无自动继续探索。

C. 先见 Guy / 先碰核心物件 / 先看车票，再读公告；确认没有丢失已获得证据、错误台词、重复跑酷软锁或提前终局。

D. 只收集一件核心，尝试进入终局；不得完成。收集两件可选，也不得完成。重复交互不增加核心计数。

E. 双核心后不立即选择，回访物件/NPC；G3 结束前 PrototypeComplete 不应为 true，之后可继续到车票，取消/关闭选择不写入 ending。

F. 可选证物任意顺序，测试每件文本、Journal、条件 banter；未收集时最终对白不提相应物件。留意手表时间、信件身份、照片钟面、录音目击时间是否一致。

G. 快速按 E、快速推进、关闭 UI、重复进入、鼠标/键盘输入、HUD 目标、重开；不跳过关键注册、不叠加对话、不锁玩家移动。

H. 自然走通主要平台路线（正常输入、不 teleport、不 fly），检查第一楼梯、靠墙跳跃、平台卡人、相机遮挡。若采用脚本移动，记录其与真人操作的区别。真人可玩性必须另行验证。

I. 从 G3 正常走到小车站，确认站牌、车票、NPC 站位和实际出口可读；提前抵达不触发终局，NPC 不重复、不在镜头内闪现；两结局均有空座镜头与淡出、无软锁或重复弹窗，结束后输入符合现有 END UI 规则。

J. 文案与情绪 QA：逐段审查吐槽是否自然，避免每段都强行笑点；保留未赴约、空座和短暂停顿的忧伤，避免惊吓、哲学总结或揭晓 The Guy 身份。

记录每条 PASS / FAIL / NOT TESTED、原因、真实截图或录屏。若自动化不能完成全流程，明确未测试，不伪称通过。

# 10\. 下一次 Playtest 的问题

不把叙事命题提前告诉试玩者。观察其能否自然走向目标、读懂矛盾以及愿不愿意与 The Guy 交谈。

1\. What did you think had happened to you, and what were you trying to do?

2\. What did the photograph and the radio tell you? Was anything confusing?

3\. Which object, if any, felt like it belonged to you? Why?

4\. How did you feel about the protagonist and the Guy? Did any dialogue feel forced or too cryptic?

5\. How did you feel at the station and after the ending? Did the choice feel like yours, and did either option seem like the wrong answer?

另外记录实际跑酷卡点与镜头不适，不将任何测试者的主观感受直接写成修复结果。

# 11\. 交付与报告

保存修改后的项目资源、完整新版对话导出（推荐 Docs/Narrative-V2/ 下以 Markdown/CSV/JSON 记录，具体格式匹配现有工具）、旧版备份和行映射说明。保留未提交工作，不未经授权 commit / push 或改 Diversion。

截图/录屏至少覆盖：死亡公告、The Guy 初见、Photograph/Radio 各自 choice、Journal、一个可选物件、小车站入口与车票交互、The Guy 终幕站位、两种 ending 的完整录屏（包括空座和淡出）；新增场景附同机位真实 before/after 与迭代编号。可使用实际桌面 Unarchived\_Narrative\_V2 或项目内 Docs/Narrative-V2/，不生成空占位图。

报告包含：实际修改文件与资产路径、旧行→新行映射、选择状态与完成逻辑、执行过的 PIE 测试及证据、实际完成范围、未完成和阻碍、待作者确认的问题。明确区分设计文档、实现、脚本验证、真人试玩。

Production Journal 或 Asset Tracker 如果有可写权限且用户明确要求更新，再按真实成果补充。当前任务仅为创建剧情与改造规范，不改变现有 Journal、资产表、仓库或 Unreal 资产。

# 12\. 作者确认的设计决定与制作边界

确认保留车站赴约但不揭晓对象；The Guy 通过细节与终幕空座演出暗示身份；Stay 和 Leave 都正式结束；新增简单车站/出口。主角稍偏荒诞吐槽，整体温暖、细品沉重，结束释然且有淡淡忧伤。

具体镜头、站点位置与模型可按实际关卡调整，但不取消终幕空间和身份暗示；不得用大型列车演出增加工期。V2.1 剧本的 20:50、空座固定机位、简短收束台词为具体设计方案，非已完成资产。若工具限制导致无法实现，准确列出阻碍与未完成验收，不能悄悄降级为旧终局。

