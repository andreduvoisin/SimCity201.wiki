### BankCustomerRole extends BaseRole implements BankCustomer
### Data
```
int mBankID;
double transaction;

List <BankAction> actions;
/*Example: (Deposit, 34.23), (Loan, 3000.23)*/

class BankAction{
  Action {Deposit, Loan, Payment, Open, Robbery};
  double amount;
}
Action Action;
{Deposit, Loan, Payment, Open, Robbery}
State state;
{None, Waiting, Moving, Teller};
Event event;
{none, Assigned, Arrived, Received};

//Agent Correspondents//
Guard guard;
Teller teller;

//GUI
BankCustomerGui mGUI;
int mTellerLocation = 0;
Semaphore atLocation = new Semaphore(0, true);
	
Timer stay = new Timer();
Boolean canLeave;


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
}

msgStopRobber(){
   //GUI Interactions
   mGUI.die();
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

pickAction(){
	action = mActions.get(0).action;
		amount = mActions.get(0).amount;
		if action = Deposit:
			mTeller.msgDeposit(this, mPerson.SSN, amount);
		
		elif action = Loan:
			mTeller.msgLoan(this, mPerson.SSN, amount); 
		
		elif action = Payment:
			mTeller.msgPayment(this, mPerson.SSN, amount);
		
		elif action = Open:
			mTeller.msgOpen(this, mPerson.SSN, amount, mPerson);
		
		elif action = Robbery:
			mTeller.msgRobbery(this, mPerson.SSN, amount);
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
		 mTransactionAmount = -1;
		 canLeave = false;
		
		mPerson.msgRoleFinished();
		mPerson.assignNextEvent();
}
```