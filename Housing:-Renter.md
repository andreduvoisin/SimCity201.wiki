##House Renter Role

###Data

    enum BillStates { Pending, Paid }
    PersonAgent me
    LandLord myLandLord
    Class Bill {
        LandLord mLandLord
        double amt
        BillState status = Pending
    }
    House mHouse = null
    Timer maintainTimer;
    Boolean TimeToMaintain = false;
    List<Bill> bills


###Actions

    RequestHousing()
        msgIWouldLikeToLiveHere(me, me.mCreditScore)

    PayBill(Bill b)
        me.bank.msgSendPayment(this, b.mLandLord, b.amt); 
        bills.remove(b)
    Maintain()
        //run timer for some period of time, animate
        h.timeSinceLastMaintenance = 0;


###Messages

    msgApplicationAccepted(House newHouse)
        mHouse = newHouse

    msgApplicationDenied()
        mHouse = null

    msgRentDue(Landlord l, double total)
        bills.add(new Bill(l, total))

    msgOverdueNotice(Landlord l, double total)
        bills.add(new Bill(l, total)
    
    msgEviction()
        mHouse = null
        DoLeaveHouse() //Some eviction animation

###Scheduler

    if (mHouse!=null)
        If there exists a Bill b in bills such that b.status == Pending
        PayBill(Bill b)

    if (TimeToMaintain)
        TimeToMaintain = false;
        maintainTimer.start()
        Maintain()