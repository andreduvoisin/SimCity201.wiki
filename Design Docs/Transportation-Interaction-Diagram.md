+ Person person
+ BusDispatch busDispatch

\# | Sender | Message | Recipient | Description
---|---|---|---|---
1 | **person** | busDispatch.msgNeedARide(this, int riderCurrentStop) | **busDispatch** | Person arrived at bus stop
2 | **bus** | person.msgBoardBus() | **person** | Bus arrived at waiting stop; instruct person to board
3 | **person** | busDispatch.msgGoingTo(this, int riderDestination) | **busDispatch** | Boarding person tells bus destination stop
4 | **bus** | person.msgAtYourStop() | **person** | Bus at destination; instruct person to get off
5 | **person** | busDispatch.msgImOff(this) | **busDispatch** | Person off bus