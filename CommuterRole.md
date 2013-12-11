Implements
+ TransportationRider

###Data
```
Location Destination, CurrentLocation;
int CurrentBusStop, DestinationBusStop;
TransportationBus Bus;
enum State { walking, atBusStop, waitingForBus, boardingBus, ridingBus, exitingBus, noNewDestination }
State state;
Person Person; // set in constructor
```

###Messages
```
msgAtBusStop(int currentStop, int destinationStop) {
    CurrentBusStop = currentStop;
    DestinationBusStop = destinationStop;
    state = atBusStop;
}

msgBoardBus() {
    state = boardingBus;
}

msgAtStop(int busStop) {
    if (busStop == DestinationBusStop) state = exitingBus;
}
```

###Scheduler
```
if (state == atBusStop)
    NotifyBus();
else if (state == boardingBus)
    BoardBus();
else if (state == exitingBus)
    ExitingBus();
else if (state == walking)
    GoToDestination();
    state = noNewDestination;
```

###Actions
```
NotifyBus() {
    Bus.msgNeedARide(this, CurrentBusStop);
    state = waiting;
}

BoardBus() {
    Person.gui.DoBoardBus();
    Bus.msgImOn(this);
    state = ridingBus;
}

ExitBus() {
    Person.gui.DoExitBus(DestinationBusStop);
    Bus.msgImOff(this);
    state = walking;
}

GoToDestination() {
    Person.gui.DoGoToDestination(Destination);
    CurrentLocation = Destination;
```

###Additional Classes
```
class Location {
    int mX;
    int mY;
    // with various accessors
}