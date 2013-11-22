See also:
+ [[BusInstance class|Transportation-BusInstance-class]]
+ [[BusStop class|Transportation-BusStop-class]]

###Data
```
ArrayList<BusInstance> Buses;
ArrayList<BusStop> BusStops;
Semaphore AtLeastOneBusy;    // 0 permits
```

###Messages
```
msgGuiArrivedAtStop(int busNum) {
    Buses.get(busNum).state = readyToUnload;
    if (NoBusesBusy()) AtLeastOneBusy.release();
}

msgNeedARide(Rider r, int riderCurrentStop) {
    BusStops.get(riderCurrentStop).WaitingPeople.add(r);
}

msgImOn(Rider r) {
    BusStops.get(r.getLocation()).mWaitingPeople.remove(r);
    if ∃ BusInstance b in Buses ∋ b.CurrentStop == r.getLocation())
            b.Riders.add(r);
            if (BusStops.get(r.getLocation()).WaitingPeople.isEmpty())
                b.state = readyToTravel;

    if (NoBusesBusy()) AtLeastOneBusy.release();
}

msgImOff(Rider r) {
    for BusInstance b in Buses
        if ∃ Rider ri in Riders ∋ (ri == r)
            iBus.mRiders.remove(iRider);
        if ∃ Rider ri in b.Riders ∋ (ri.Destination == b.CurrentStop)
            return;
        b.state = readyToBoard;

    if (NoBusesBusy()) AtLeastOneBusy.release();
}
```

###Scheduler
```
if ∃ BusInstance b in Buses ∋ (b.state == readyToUnload)
    if (! b.Riders.isEmpty())
        TellRidersToGetOff();
if ∃ BusInstance b in Buses ∋ (b.state == readyToBoard)
    if (! BusStops.get(b.CurrentStop).WaitingPeople.isEmpty())
        TellRidersToBoard();
if ∃ BusInstance b in Buses ∋ (b.state == readyToTravel)
    AdvanceToNextStop();
```

###Actions
```
TellRidersToGetOff() {
    for BusInstance b in Buses
        b.state = unloading;
        boolean needToWait = false;
        if ∃ Rider r in Riders ∋ (r.Destination == b.CurrentStop)
            needToWait = true;
            r.msgAtYourStop();

        if (! needToWait) b.state = readyToBoard;

    if (! NoBusesBusy())
        AtLeastOneBusy.acquire();
}

TellRidersToBoard() {
    for BusInstance b in Buses
        if (BusStops.get(b.CurrentStop).WaitingPeople.isEmpty())
            b.state = readyToTravel;
        else
            b.state = boarding;
            for Rider r in BusStops.get(b.CurrentStop).WaitingPeople
                r.msgBoardBus();

    if (! NoBusesBusy())
        AtLeastOneBusy.acquire();
}

AdvanceToNextStop() {
    for BusInstance b in Buses
        b.state = traveling;
        b.gui.DoAdvanceToNextStop();
        b.CurrentStop = (b.CurrentStop + 1) % BusStops.size();

    AtLeastOneBusy.acquire();
}

boolean NoBusesBusy() {
    if ∃ BusInstance b in Buses ∋ b.isBusy()    // see BusInstance.isBusy()
        return false;
    return true;
}
```