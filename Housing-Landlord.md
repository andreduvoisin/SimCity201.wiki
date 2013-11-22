##Landlord Role
 
###Data
 
    PersonAgent me
    Timer mRentTimer;
    SimCityGui gui
    List<Renter> mRenterList;
    List<House> mHousesList
    int mMinCreditScoreRequirement;
    Enum RenterState{RentPaid, OwesRent, RentOverdue};
    Boolean mTimeToCheckRent = false;
 
    Class Renter(){
            PersonAgent p;
            RenterState mState;
            int mCreditscore; 
            House mHouse; 
    }
 
 
###Messages

    msgIWouldLikeToLiveHere(Person p, int creditScore){
        RenterList.add(new Renter(p, creditScore));
    }
 
    msgHereIsBankStatement(int SSN, double paymentAmt){
        Renter r = FindRenter(SSN);
        r.state = RentPaid;
    }

 
 
###Scheduler

    If there exists Renter r in RenterList such that r.state = ApplyingForHousing then 
        ReviewApplicant(p);
 
    If(TimeToCheckRent) and there exists Renter r in RenterList {}
        TimeToCheckRent = false;
        entTimer.start()

        For each Renter r in RenterList
            If r.state = RentOverdue then GiveEvictionNotice(r);

        For each Renter r in RenterList
            If r.state = OwesRent then GiveRentOverdueNotice(r);

        For each Renter r in RenterList
            If r.state = RentPaid then GiveRentDueNotice(r); 
    }

 

###Actions

    ReviewApplicant(Renter r){
        If(r.creditscore >= minCreditScore)
            r.house =HouseList.house; //TO BE IMPLEMENTED 
            r.house.occupant = r.p;
            r.p.msgApplicationAccepted(r.house);
            r.state = RentPaid;
        else
            r.p.msgApplicationDenied();
            RenterList.remove(r);
    }

    GiveRentDueNotice(Renter r){
        r.state = OwesRent;
        r.p.msgRentDue(this, r.house.rent); 
    }

    GiveRentOverdueNotice(Renter r){
        r.state = RentOverdue
        r.p.msgRentOverdueNotice(this, r.house.rent);
    }

    GiveEvictionNotice(Renter r){
        r.p.msgEviction(); 
        HousesList.get(r.house).occupant = null 
        RenterList.remove(r); 
    }

