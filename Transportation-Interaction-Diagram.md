+ Person person
+ BusAgent bus

\# | Sender | Message | Recipient | Description
---|---|---|---|---|---
1 | **person** | bus.msgNeedARide(this, int riderCurrentStop) | **bus** | Person arrived at bus stop
2 | **bus** | person.msgBoardBus() | **person** | Bus arrived at waiting stop; instruct person to board
3 | **person** | bus.msgGoingTo(this, int riderDestination) | **bus** | Boarding person tells bus destination stop
4 | **bus** | person.msgAtYourStop() | **person** | Bus arrived at destination stop; instruct person to get off