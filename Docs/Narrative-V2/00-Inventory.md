# Narrative V2.1 Inventory

```json
{
  "date": "2026-11-30",
  "content_root": "/Game/Inarchived",
  "dialogue_tables": [
    "DT_DeathNotice",
    "DT_Photograph",
    "DT_Radio",
    "DT_CarbonRegister",
    "DT_ChangedStreet",
    "DT_DepartureTicket",
    "DT_EmptySeat",
    "DT_FreshFootprints",
    "DT_StoppedWatch",
    "DT_UnsentLetter",
    "DT_WornKey",
    "DT_GuyRedirect",
    "DT_GuyEnding",
    "DT_GuyAfterChoice"
  ],
  "core_evidence_ids": [
    "PhotoAfterDeath",
    "WitnessRecording"
  ],
  "ending_ticket_id": "DepartureTicket",
  "optional_ids": [
    "StoppedWatch",
    "WornKey",
    "UnsentLetter",
    "EmptySeat",
    "ChangedStreet",
    "CarbonRegister",
    "FreshFootprints"
  ],
  "blueprints": {
    "progress": "/Game/Inarchived/Blueprints/BP_PrototypeProgressManager",
    "questioner": "/Game/Inarchived/Town/Blueprints/BP_TownQuestioner",
    "town_record": "/Game/Inarchived/Blueprints/BP_TownRecord",
    "character": "/Game/ThirdPerson/Blueprints/BP_ThirdPersonCharacter",
    "dialogue_widget": "/Game/Week8/WBP_DialogueLinear",
    "journal": "/Game/Inarchived/UI/WBP_EvidenceJournal"
  },
  "level": "/Game/Inarchived/Maps/Lvl_TownBlock",
  "notes": [
    "bPrototypeComplete currently set by EvidenceCount >= 2",
    "TownQuestioner gates DT_GuyEnding on PhotoAfterDeath AND WitnessRecording",
    "Leave/Remain offered in town after DT_GuyEnding; V2.1 moves to station",
    "FText in BP historically needs manual/editor write"
  ]
}
```
