###Data
```
boolean Hungry;
boolean TimeToMaintain;
boolean TimeToCheckRent;
House House;
```

###Messages
```
msgTimeToCheckRent() {
    TimeToCheckRent = true;
}

msgTimeToMaintain() {
    TimeToMaintain = true;
}

msgEatAtHome() {
    Hungry = true;
}
```

###Scheduler
```
Each role that extends Housing Base Role implements its own scheduler
```

###Actions
```
EatAtHome() {
    gui.DoCookAndEatFood();
    gui.DoGoRelax();
}

Maintain() {
    gui.DoMaintainHouse();
    gui.DoGoRelax();
}
```