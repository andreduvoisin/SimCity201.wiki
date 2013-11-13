+ Person person
+ BusAgent Bus

\# | Sender | Message | Recipient | Description
---|---|---|---|---|---
1 | **person** | msgNeedARide(this, int riderCurrentStop) | **Bus** | Person arrived at bus stop
2 | **Bus** | person.msgBoardBus() | **person** | Bus arrived at waiting stop; instruct person to board
3 | **Bus** | person.msgAtYourStop() | **person** | Bus arrived at destination stop; instruct person to get off