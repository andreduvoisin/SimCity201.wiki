Message Number | **Sender** | Message | Parameters | **Recipient** | Description
--- | --- | --- | --- | --- | ---
1. | **person** | msgNeedARide | (Person) this, int riderCurrentStop | **Bus** | Person arrived at bus stop
1.1 | (bus action) | mBusStops.get(riderCurrentStop) | .waitingPeople.add(person) | Bus adds person to stop's waiting list
2. | **Bus** | person.msgBoardBus() |  | *person* | Bus arrived at waiting stop; instruct person to board
2.1 | (bus action) | mBusStops.get(mBusCurrentStop) | .remove(person) | Bus removes person from stop's waiting list
3. | **Bus** | person.msgAtYourStop() |  | **person** | Bus arrived at destination stop; instruct person to get off