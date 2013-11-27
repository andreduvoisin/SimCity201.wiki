### BankCustomerRole extends BaseRole implements BankCustomer
### Data
```
double transaction;

List <BankAction> actions;
/*Example: (Deposit, 34.23), (Loan, 3000.23)*/

class BankAction{
  Action {Deposit, Loan, Payment, Open, Robbery};
  double amount;
}

State state;
{None, Waiting, Moving, Teller};
Event event;
{none, Assigned, Arrived, Received};

//Agent Correspondents//
Guard guard;
Teller teller;
```

### Messages
```
msgGoToTeller(Teller t){
	this.teller = t;
	event = Assigned;
}

msgAtLocation(){
	//from gui
	event = Arrived;
}

msgHereIsBalance(double balance){
	transaction = balance;
	event = Received;
}

msgHereIsLoan(double loan)}
	transaction = loan;
	event = Received;
	state = received;
}

msgStopRobber(){
        //GUI Interactions
}
```

### Scheduler
```
if state = none && event = none:
	waitInLine()
	state = waiting;
if state = waiting && event = assigned:
	goToTeller();
	state = moving;
if state = moving && event = arrived:
	state = teller;
if state = teller && event = arrived:
	pickAction();
        event = none;
if state = teller && event = received:
	processTransaction();
	event = arrived;
```

### Actions
```
waitInLine(){
	guard.msgNeedService(this);
}

Leave(){
	//gui doLeave();
}

initiateTransaction(){
        if (actions is empty)
          leave()
	action = actions[0].key   (string)
	amount = actions[0].value (double)

	if action = deposit:
		teller.msgDeposit(this, SSN, amount);
	elif action = loan:
		teller.msgLoan(this, SSN, amount);
	elif action = payment:
		teller.msgPayment(this, SSN, amount);
	elif action = open:
		teller.msgOpen(this, SSN, amount);
	elif action = robbery:
		teller.msgRobbery(this, SSN, amount);
}
		
processTransaction(){
	action = actions[0].key   (string)
	amount = actions[0].value (double)
	*actions.remove(top)*

	if action = deposit:
		cash += transaction;
	elif action = loan:
		cash += transaction;
		if(transaction = 0):
			//loan rejected
		else:
			//loan successful
                        cash += transaction
                        loan = transaction
	elif action = payment:
		loan -= transaction
	elif action = open:
		cash = transaction
	elif action = robbery:
		cash += amount;
}

leave(){
         teller.msgLeaving();
```