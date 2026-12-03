# Narrative V2.1 Implementation Report

Date: 2026-11-30  
Scope: P0 per Unarchived_Narrative_Implementation_V2.1.md  
VC: Diversion — no commit performed.

## Modified assets

### Dialogue DataTables (`/Game/Inarchived/Dialogue/`)
Rewritten to V2.1 Design §4–5 lines:
- DT_DeathNotice, DT_Photograph, DT_Radio
- DT_StoppedWatch, DT_WornKey, DT_UnsentLetter, DT_EmptySeat
- DT_ChangedStreet, DT_CarbonRegister, DT_FreshFootprints
- DT_DepartureTicket (early only)
- DT_GuyRedirect (G1), DT_GuyEnding (G3), DT_GuyAfterChoice

### New DataTables
- DT_GuyPreNotice, DT_GuyG0, DT_GuyG2P, DT_GuyG2R, DT_GuyG4
- DT_DepartureTicketReady
- DT_GuyAfterLeave, DT_GuyAfterStay

### Blueprints
- `BP_PrototypeProgressManager` — RegisterEvidence no longer sets PrototypeComplete; helpers added (HasBothCores empty stub; flags via CollectedEvidenceIDs)
- `BP_TownQuestioner` — Talk state machine (pre-notice/G0/G1/G2P/G2R/G3/G4); MoveToStation; StationLocation
- `BP_TownRecord` — OpenConversation ticket-ready Leave/Stay path; OfferChoice only for PhotoAfterDeath / WitnessRecording (optionals are linear, no old philosophy A/B)
- `BP_ThirdPersonCharacter` — RefreshJournal V2.1 goals (no floating routes; END/STAY); HandleQuestionerResponse flags + hide Guy; ResolveFinished FinalChoice → ending; MarkDeathNoticeRead only when EvidenceID is DeathNotice (early ticket no longer falsely marks notice read)

### Level `Lvl_TownBlock`
- Station props: StationBench, StationSign, StationLamp near FinalGate (~5800,200)
- Record_DepartureTicket moved to (5720, 220, 80)
- StationEmptySeatCam placed
- Questioner.StationLocation = (5780, 180, 0)
- Photo/Radio/optional JournalLabels + core choices updated on instances
- DepartureTicket `bCountsAsEvidence=false`

### Docs / polish
- `Docs/Narrative-V2/` inventory, row mapping, exports
- `Tools/InvestigationPolish/narrative.json` rewritten to V2.1
- Backup of old Dialogue export under `Docs/Narrative-V2/backup/`

## State machine (runtime)

Flags stored in `CollectedEvidenceIDs`:
- `Flag_GuyMet` after G0
- `Flag_EndingConversationSeen` after G3 (+ teleport Guy to StationLocation)
- `Flag_StationEndingSeen` after G4
- Core IDs remain `PhotoAfterDeath`, `WitnessRecording`
- `bPrototypeComplete` only on Leave/Stay FinalChoice (ticket ready or Guy final path)
- Empty-seat beat: hide The Guy on final choice (shared); camera actor present for manual/view target follow-up

## Known gaps / NOT fully automated
- Full human playthrough A–I (needs real input / long PIE)
- Banter menu (P1) — absurdism anchor is in DT_StoppedWatch
- Sequenced empty-seat camera blend + 2–4s hold + fade (minimal hide-NPC done; CameraActor placed)
- Pre-notice Photograph early dialogue variant (uses single DT; notice-time joke still present)
- Empty helper graphs HasBothCores/Mark* on ProgressManager are stubs; flags use RegisterEvidence IDs instead
