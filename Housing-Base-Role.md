###Data
    
    boolean mHungry
    boolean mTimeToMaintain
    boolean mTimeToCheckRent
    CityHouse mHouse

###Messages

    msgTimeToCheckRent()
        mTimeToCheckRent = true;

    msgTimeToMaintain()
        mTimeToMaintain = true;

    msgEatAtHome()
        mHuntry = true;

###Scheduler

    Each role that extends Housing Base Role implements its own scheduler

###Actions

    EatAtHome()
        DoCookAndEatFood() //GUI animation
        DoGoRelax() //GUI Animation

    Maintain()
        DoMaintainHouse() //GUI animation
        DoGoRelax() //GUI Animation

    