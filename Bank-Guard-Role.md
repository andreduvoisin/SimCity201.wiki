### BankGuardRole extends BaseRole implements BankGuard

### Data

```
Map  <BankTeller, Boolean> tellers;
List <BankCustomer> customers;
List <BankCustomer> criminals;
int mBankID;
//GUI
BankGuardGui mGUI;
```

### Messages

```

msgNeedService(Customer c){
	customers.add(c);
}

msgReadyToWork(Teller t){
	tellers.put(t, true);
}
msgOffWork(Teller t){
	tellers.remove(t);
}
msgRobberAlert(Customer c){
	criminals.add(c);
}

msgOffWork(BankTeller t){
		mTellers.put(t, false);
}
```

### Scheduler

```
if there exists a c in criminals:
	killRobber(c);
        criminals.remove(c);
if there exists a c in customers AND
there exists a t in tellers such that t.available:
	provideService(c, t);
        customer.remove(c);
        tellers.put(t, false);
```

### Actions

```
killRobber(Customer c){
	//GUI Interactions
        c.msgStopRobber();
		customer.remove(c);
}

provideService(Customer c, Teller t){
	c.msgGoToTeller(t);
}
```
