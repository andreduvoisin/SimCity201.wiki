###Data

    enum EnumBillState { Pending, Paid }
    PersonAgent me
    LandLord myLandLord
    Class Bill {
        int mLandLordSSN;
        double mAmt
        EnumBillState mStatus = Pending
    }
    House mHouse = null //From HousingBaseRole
    Boolean mTimeToMaintain = false;
    List<Bill> mBills

###Messages

    msgApplicationAccepted(House newHouse)
        mHouse = newHouse

    msgApplicationDenied()
        mHouse = null

    msgRentDue(int LandLordSSN, double total)
        mBills.add(new Bill(ssn, total))

    msgOverdueNotice(int LandLordSSN, double total)
        mBills.add(new Bill(ssn, total))
    
    msgEviction()
        mHouse = null
        DoLeaveHouse() //Some eviction animation

###Scheduler

    if (mHouse!=null)
        If there exists a Bill b in bills such that b.status == Pending
        PayBill(Bill b);

    if (mHungry) {
        EatAtHome();

    if (mTimeToMaintain)
        TimeToMaintain = false;
        Maintain()

###Actions

    RequestHousing()
        myLandLord.msgIWouldLikeToLiveHere(this, mPerson.getCash(), mPerson.getSSN())

    PayBill(Bill b)
        me.bank.msgSendPayment(mPerson.getSSN(), b.mLandLordSSN, b.amt); 
        bills.remove(b)

    Maintain() // In Housing Base Role
       
    EatFood() // In Housing Base Role