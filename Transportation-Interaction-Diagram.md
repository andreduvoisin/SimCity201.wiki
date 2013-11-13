Use:
+ Person p
+ BusAgent Bus

\# | Sender | Message | Recipient | Description
---|---|---|---|---|---
1 | **p** | msgNeedARide(this, int riderCurrentStop) | **Bus** | Person arrived at bus stop
2 | **Bus** | person.msgBoardBus() | **p** | Bus arrived at waiting stop; instruct person to board
3 | **Bus** | person.msgAtYourStop() | **p** | Bus arrived at destination stop; instruct person to get off