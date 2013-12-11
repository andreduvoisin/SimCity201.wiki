###Data
 
    PersonAgent mPerson
    List<Renter> mRenterList;
    List<House> mHousesList
    int mMinCash;
    int mMinSSN;
    EnumRenterState{Initial, ApplyingForHousing, RentPaid, OwesRent, RentOverdue};
    
    //Additional data from Housing Base Role
    
    Class Renter(){
            HousingRenter mRenter;
            EnumRenterState mState;
            double mCash;
            int SSN; 
            CityHouse mHouse; 
    }
 
 
###Messages

    msgIWouldLikeToLiveHere(HousingRenter r, double cash, int SSN){
        RenterList.add(new MyRenter(r, cash, SSN));
        //Initial state is ApplyingForHousing
    }
 
    msgHereIsPayment(int SSN, double paymentAmt){
        mPerson.setCash(mPerson.getCash() + paymentAmt);
        MyRenter r = FindRenter(SSN);
        r.mState = EnumRenterState.RentPaid;
    }

 
 
###Scheduler

    if(mTimeToCheckRent and mRenterList.size > 0) 
        mTimeToCheckRent = false;
        return true;

    If there exists Renter r in RenterList such that r.state = ApplyingForHousing then 
        ReviewApplicant(r);
 
    if(mHungry)
        mHungry = false;
        EatAtHome();

    if(mTimeToMaintain)
        mTimeToMaintain = false;
        Maintain();

###Actions

    CollectRent() {
        For MyRenter renter in mRenterList
            if (renter.mState = RentOverDue)
                GiveEvictionNotice(renter)
                mRenterList.remove(renter)
        For MyRenter renter in mRenterList
            if (renter.mState = OwesRent)
                GiveRentOverDueNotice(renter)
        For MyRneter renter in mRenterList
            if (renter.mState = RentPaid)
                GiveRentDueNotice(renter)

    ReviewApplicant(Renter r){
        If(r.mCash > mMinCash and r.SSN > mMinSSN)
            for(CityHouse h: mHousesList)
                if (h.mOccupant == null)
                    r.mHouse = h
                    r.mHouse.mOccupant = r.mRenter
                    r.mRenter.msgApplicationAccepted(r.mHouse)
                    r.mState = RendPaid
            r.mRenter.msgApplicationDenied()
            mRenterList.remove(r)
        else
            r.mRenter.msgApplicationDenied();
            mRenterList.remove(r);
    }

    GiveRentDueNotice(MyRenter r){
        r.state = OwesRent;
        r.mRenter.msgRentDue(mPerson.getSSN(), r.mHouse.mRent); 
    }

    GiveRentOverdueNotice(MyRenter r){
        r.state = RentOverdue
        r.mRenter.msgRentDue(mPerson.getSSN(), r.mHouse.mRent); 
    }

    GiveEvictionNotice(MyRenter r){
        r.mRenter.msgEviction(); 
        mHousesList.get(r.house).occupant = null 
        mRenterList.remove(r); 
    }

