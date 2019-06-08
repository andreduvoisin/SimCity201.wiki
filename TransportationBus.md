### Data

```
ArrayList<TransportationBusStop> BusStops;
ArrayList<TransportationRider> Riders;
int CurrentStop = 0;
enum State { traveling, ReadyToTravel, ReadyToUnload, ReadyToBoard }
State state = ReadyToBoard;
CityBus gui;
```

### Messages

```
msgGuiArrivedAtStop() {
    CurrentStop = (CurrentStop + 1) % BusStops.size();
    state = ReadyToUnload;
}

msgNeedARide(TransportationRider r, int riderCurrentStop) {
    BusStops.get(riderCurrentStop).WaitingPeople.add(r);
}

msgImOn(Rider r) {
    BusStops.get(CurrentStop).WaitingPeople.remove(r);
    Riders.add(r);
}

msgImOff(TransportationRider r) {
    Riders.remove(r);
}
```

### Scheduler

```
if (state == ReadyToUnload)
    TellRidersToGetOff();
else if (state == ReadyToBoard)
    TellRidersToBoard();
else if (state == ReadyToTravel)
    AdvanceToNextStop();
```

### Actions

```
TellRidersToGetOff() {
    for (TransportationRider r : Riders)
        r.msgAtStop(CurrentStop);
    state = ReadyToBoard;
}

TellRidersToBoard() {
    for (TransportationRider r : BusStops.get(CurrentStop).WaitingPeople)
        r.msgBoardBus();
    state = ReadyToTravel;
}

AdvanceToNextStop() {
    state = traveling;
    gui.DoAdvanceToNextStop();
}
```

### Additional Classes

```
class TransportationBusStop {
    ArrayList<TransportationRider> WaitingPeople;
}
```
