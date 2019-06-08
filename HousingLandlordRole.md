Extends [[HousingBaseRole|HousingBaseRole]]

### Data

```
Person person;
List<Renter> RenterList;
List<House> HousesList
int MinCash;
int MinSSN;
enum RenterState{ Initial, ApplyingForHousing, RentPaid, OwesRent, RentOverdue };
```

### Messages

```
msgIWouldLikeToLiveHere(HousingRenter r, double cash, int SSN) {
    RenterList.add(new MyRenter(r, cash, SSN)); // Initial state is ApplyingForHousing
}

msgHereIsPayment(int SSN, double paymentAmt) {
    person.setCash(person.getCash() + paymentAmt);
    MyRenter r = FindRenter(SSN);
    r.State = RentPaid;
}
```

### Scheduler

```
if (TimeToCheckRent and RenterList.size() > 0) {
    TimeToCheckRent = false;
    CollectRent();
}
else if ∃ (Renter r in RenterList) ∋ (r.state == ApplyingForHousing) {
    ReviewApplicant(r);
}
else if (Hungry) {
    Hungry = false;
    EatAtHome();
}
else if (mTimeToMaintain) {
    mTimeToMaintain = false;
    Maintain();
}
```

### Actions

```
CollectRent() {
    for (MyRenter renter in RenterList) {
        if (renter.State == RentOverDue) {
            GiveEvictionNotice(renter);
            mRenterList.remove(renter);
        }
    }
    for (MyRenter renter in RenterList) {
        if (renter.State == OwesRent) {
            GiveRentOverDueNotice(renter);
        }
    }
    for (MyRenter renter in RenterList) {
        if (renter.State == RentPaid) {
            GiveRentDueNotice(renter);
        }
    }
}

ReviewApplicant(Renter r) {
    if (r.Cash > MinCash and r.SSN > MinSSN) {
        for (CityHouse h in HousesList) {
            if (h.Occupant == null) {
                r.House = h;
                r.House.Occupant = r.Renter;
                r.Renter.msgApplicationAccepted(r.House);
                r.State = RentPaid;
                return;
            }
        }
        r.Renter.msgApplicationDenied();
        RenterList.remove(r);
    }
    else {
        r.Renter.msgApplicationDenied();
        RenterList.remove(r);
    }
}

GiveRentDueNotice(MyRenter r) {
    r.state = OwesRent;
    r.Renter.msgRentDue(Person.getSSN(), r.House.Rent);
}

GiveRentOverdueNotice(MyRenter r) {
    r.state = RentOverdue;
    r.Renter.msgRentDue(mPerson.getSSN(), r.House.Rent);
}

GiveEvictionNotice(MyRenter r) {
    r.Renter.msgEviction();
    HousesList.get(r.house).occupant = null
    RenterList.remove(r);
}
```

### Additional Classes

```
class MyRenter {
    HousingRenter mRenter;
    RenterState State;
    double Cash;
    int SSN;
    CityHouse House;
}
```
