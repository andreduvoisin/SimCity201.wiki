Extends [[HousingBaseRole|HousingBaseRole]]

### Data

```
enum BillState { Pending, Paid }
PersonAgent person;
LandLord myLandLord;
House House;
Boolean TimeToMaintain = false;
List<Bill> Bills;
```

### Messages

```
msgApplicationAccepted(House newHouse) {
    House = newHouse;
}

msgApplicationDenied() {
    mHouse = null;
}

msgRentDue(int landlordSSN, double total) {
        Bills.add(new Bill(landlordSSN, total));
}

msgOverdueNotice(int landlordSSN, double total) {
        Bills.add(new Bill(landlordSSN, total));
}

msgEviction() {
    House = null;
    DoLeaveHouse();
}
```

### Scheduler

```
if (requestHousing) {
    requestHousing = false;
    RequestHousing();
}
else if (House != null) {
    if ∃ (Bill b in Bills) ∋ (b.status == Pending) {
        PayBill(Bill b);
    }
}
else if (Hungry) {
    Hungry = false;
    EatAtHome();
}
else if (TimeToMaintain) {
    TimeToMaintain = false;
    Maintain();
}
```

### Actions

```
RequestHousing() {
    myLandLord.msgIWouldLikeToLiveHere(this, person.getCash(), person.getSSN());
}

PayBill(Bill b) {
    person.bank.msgSendPayment(person.getSSN(), b.mLandLordSSN, b.amt);
    Bills.remove(b);
}
```

> `Maintain()` and `EatFood()` in HousingBaseRole

### Additional Classes

```
class Bill {
    int LandLordSSN;
    double Amt;
    BillState Status = Pending;
}
```
