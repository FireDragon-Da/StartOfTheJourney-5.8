# Row Mapping V2.1

```json
{
  "strategy": "Replace linear text in existing DTs; add new Guy state DTs; expand row counts as needed",
  "existing_rewritten": [
    "DT_DeathNotice",
    "DT_Photograph",
    "DT_Radio",
    "DT_StoppedWatch",
    "DT_WornKey",
    "DT_UnsentLetter",
    "DT_EmptySeat",
    "DT_ChangedStreet",
    "DT_CarbonRegister",
    "DT_FreshFootprints",
    "DT_DepartureTicket",
    "DT_DepartureTicketReady",
    "DT_GuyPreNotice",
    "DT_GuyG0",
    "DT_GuyRedirect",
    "DT_GuyG2P",
    "DT_GuyG2R",
    "DT_GuyEnding",
    "DT_GuyG4",
    "DT_GuyAfterChoice",
    "DT_GuyAfterLeave",
    "DT_GuyAfterStay"
  ],
  "new_tables": [
    "DT_GuyPreNotice",
    "DT_GuyG0",
    "DT_GuyG2P",
    "DT_GuyG2R",
    "DT_GuyG4",
    "DT_DepartureTicketReady",
    "DT_GuyAfterLeave",
    "DT_GuyAfterStay"
  ],
  "repurposed": {
    "DT_GuyRedirect": "G1 no-core repeat",
    "DT_GuyEnding": "G3 both cores",
    "DT_GuyAfterChoice": "shared final line (See you tomorrow)",
    "DT_DepartureTicket": "early ticket only"
  }
}
```
