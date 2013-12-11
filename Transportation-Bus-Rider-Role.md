###Data
```
BusDispatch BusDispatch;
int CurrentLocation;
int Destination;
enum State { none, askForRide, waiting, toldToBoard, boarding, boarded, riding, atDestination, exiting }
State state;
```

###Messages
```
msgBoardBus() {
    state = toldToBoard;
}

msgAtYourStop() {
    state = atDestination;
}
```

###Scheduler
```
if (state == askForRide)
    AskForRide();
else if (state == toldToBoard)
    BoardBus();
else if (state == boarded)
    TellBusBoarded();
else if (state == atDestination)
    ExitBus();
```

###Actions
```
AskForRide() {
    BusDispatch.msgNeedARide(this, CurrentLocation);
    state = waiting;
}

BoardBus() {
    gui.DoBoardBus();
    state = boarding;    // when gui done, state = boarded
}

TellBusBoarded() {
    BusDispatch.msgImOn(this);
}

ExitBus() {
    gui.DoExitBus();
    state = exiting;    // when gui done, state = none;
}
```