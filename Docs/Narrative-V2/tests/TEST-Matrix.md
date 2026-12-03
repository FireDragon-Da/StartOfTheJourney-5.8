# Test Matrix V2.1

| ID | Case | Result | Notes |
|----|------|--------|-------|
| A | Notice→Guy→Photo(A)→Radio(A)→G3→Station→Leave→empty seat→END/LEAVE | NOT TESTED (full) | Logic wired; needs human PIE |
| B | Radio(B)→Photo(B)→Stay path | NOT TESTED (full) | Same |
| C | Pre-order Guy/core/ticket before notice | PARTIAL | State machine allows; ticket early uses DT_DepartureTicket |
| D | Single core / optionals only cannot end | PASS (logic) | FinalChoice gated on ticketReady=endingSeen+stationSeen; PrototypeComplete only on FinalChoice |
| E | Dual core without choosing | PASS (logic) | G3 does not set PrototypeComplete |
| F | Optional objects text/journal | PASS (asset) | DT + JournalLabel prefixes applied |
| G | Rapid E / UI | NOT TESTED | |
| H | Natural traversal parkour | NOT TESTED | P1; no move param changes |
| I | Station readable; early ticket no end; single NPC | PASS (editor) | Station screenshot saved; ticket at station; one Questioner |

## Editor verification 2026-11-30
- Simulate PIE started; `BP_PrototypeProgressManager` present in PIE world
- Viewport capture: `tests/station_viewport.png` shows StationBench, StationSign, StationLamp, Record_DepartureTicket, FinalGate
- DT_GuyEnding row 01/20 verified V2.1 lines
- RefreshJournal DSL contains END/STAY and no "floating routes"
