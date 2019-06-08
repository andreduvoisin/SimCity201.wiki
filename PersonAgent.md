## PersonAgent extends Agent implements Person

### Data

```
//Static Data//
int sSSN;

//Roles & Jobs//
EnumJobType {Bank, Housing, Market, Restaurant, etc}
EnumRestaurantRole {Host, Cook, Cashier, Waiter, Customer}
Map<Role, Boolean> mRoles;
HousingBaseRole mHouseRole;
Role mJobRole;
Boolean mAtJob;

//Lists//
List<Person> mFriends;
SortedSet<Event> mEvents;
Map<EnumItemType, Integer> mItemInventory;
Map<EnumItemType, Integer> mItemsDesired;
Set<Location> mHomeLocations;

//Personal Variables//
String mName;
int mTimeShift;
double mCash;
double mLoan;
boolean mHasCar;

//Role References//
CityPerson mPersonGui;
BankMasterTellerRole mMasterTeller;

//PAEA Helpers//
Semaphore semAnimationDone;
Boolean mRoleFinished;
```

### Messages

```
msgTimeShift(){
  mRoleFinished = true;
  if (Time.GetShift() == mTimeShift){
    mJobRole in mRoles is true
  }
  //Leave Job//
  if (it is the time shift after job)
    mAtJob = false;
    mJobRole in mRoles is false
    mPersonGui.setPresent()
}
msgAddEvent(Event event){
  if event is RSVP 1
    might be ignored
  else
    mEvents.add(event)
}
msgAnimationDone(){
  if semAnimationDone has no permits left:
    semAnimationDone.release();
}
msgRoleFinished(){
  mRoleFinished = true;
  mPersonGui.setPresent();
  roles in mRoles set to false
}
msgHereIsPayment(int senderSSN, double amount){
  mCash+=amount;
}
msgOverdrawnAccount(double loan){
  mLoan += loan;
}
```

### Scheduler

```
if mRoleFinished and !mAtJob:
  iterate through mEvents:
    if event time <= Time.getTime()
      processEvent(event);
      return true;

for roles in mRoles:
  if role is active:
    role.pickAndExecuteAnAction();
    return true;
```

### Actions

```
processEvent(Event event){
  mAtJob = false;
  if event == GET_CAR:
    getCar();
  elif event == EAT:
    eatFood();
    mEvents.add(new Event(event, 24));
  elif event == DEPOSIT_CHECK:
    depositCheck();
  elif event == ASK_FOR_RENT:
    invokeRent();
  elif event == MAINTAIN_HOUSE:
    invokeMaintainence();
  elif event == INVITE1:
    inviteToParty();
  elif event == INVITE2:
    reinviteDeadbeats();
  elif event == RSVP1:
    respondToRSVP();
  elif event == RSVP2:
    respondToRSVP();
  elif event == PARTY:
    throwParty(event);
  elif event == JOB:
    goToJob(); mAtJob = true;
    mEvents.add(new Event(event, 24));

  mEvents.remove(event);
}
goToJob(){
  mPersonGui.DoGoToDestination(mJobLocation);
  mJobRole in mRoles set to active
}
getCar(){
  mPersonGui.DoGoToDestination(ContactList.MARKET);
  MarketCustomer role set to active
  mItemsDesired.put(CAR, 1);
  mHasCar = true;
}
eatFood(){
  if isCheap() and has house:
    mHouseRole.msgEatAtHome();
    mPersonGui.DoGoToDestination(ContactList.HOME);
  else:
    RestaurantCustomer role set to active
    restaurantChoice = mRestaurantNumber;
    mPersonGui.DoGoToDestination(ContactList.RESTAURANT.restaurantChoice);
}
isCheap(){
  if has loan or cash < 30:
    return true;
  return false;
}
depositCheck(){
  mPersonGui.DoGoToDestination(ContactList.BANK);
  int deposit = check;
  BankCustomer role set to active
  bankCustomerRole.mActions.add(new BankAction(Deposit, check));
  if person has loan:
    bankCustomerRole.mActions.add(new BankAction(Payment, cash));
}
planParty(int time){
  mEvents.add(new Event(Invite1, time));
  mEvents.add(new Event(Invite2, time+4));
  mEvents.add(new Event(Party, time+32));
}
throwParty(Event event){
  mPersonGui.DoGoToDestination(event.mLocation);
  mHouseRole.gui.setPresent();
  go to host house
  mHouseRole.gui.DoParty();
}
inviteToParty(){
  for all friends:
    Event party = new Event(Party, 24));
    Event rsvp = new Event(Rsvp1, -1));
    friend.msgAddEvent(rsvp);
    friend.msgAddEvent(party);
}
reinviteDeadbeats(){
  for list of attendees in party event:
    Event rsvp2 = new Event (Rsvp2, -1);
    friend.msgAddEvent(rsvp2);
}
respondToRSVP(){
  if party is during job shift:
    remove self from list of attendees;
  else:
    set self to true in attendee map;
}
invokeRent(){
  mHouseRole.msgTimeToCheckRent();
}
invokeMaintainence(){
  mJobRole.msgTimeToMaintain;
}
```

### Utilities

```
public void addRole(Role r) {
	roles.add(r);
	r.setPerson(this);
}
public void removeRole(Role r) {
	roles.remove(r);
}
//Standard getters/setters for variables//
```
