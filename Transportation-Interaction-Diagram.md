+ Person person
+ BusAgent bus

\# | Sender | Message | Recipient | Description
---|---|---|---|---|---
1 | **person** | bus.msgNeedARide(this, int riderCurrentStop) | **bus** | Person arrived at bus stop
2 | **bus** | person.msgBoardBus(this) | **person** | Bus arrived at waiting stop; instruct person to board
3 | **person** | bus.msgGoingTo(this, int riderDestination) | **bus** | Boarding person tells bus destination stop
4 | **bus** | person.msgAtYourStop() | **person** | Bus at destination; instruct person to get off
5 | **person** | bus.msgImOff(this) | **bus** | Person off bus