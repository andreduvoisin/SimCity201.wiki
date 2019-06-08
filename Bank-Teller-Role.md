## BankTellerRole extends BaseRole implements BankTeller

### Data

```
class BankAccount{
	Person person;
	double loan = 0;
	double balance = 0;
}

int mBankID;

class MyCustomer{
        int SSN;
        PersonAgent person;
	BankCustomer customer;
        double amount;
	Transaction {none, deposit, open, loan, payment, robbery}
}
//Gui Coordinate//
int location;

//Agent Correspondents//
Guard guard;
MyCustomer customer;
BankMasterTeller msterTeller;

//Database//
Map <Integer, Integer> accountIndex;
List <BankAccount> accounts;
```

### Messages

```
msgDeposit(Customer c, int SSN, double amount){
	customer.c = c;
	customer.amount = amount;
	customer.transaction = deposit;
}

msgLoan(Customer c, int SSN, double amount){
	customer.c = c;
        customer.SSN = SSN;
	customer.amount = amount;
	customer.transaction = loan;
}

msgPayment(Customer c, int SSN, double amount){
	customer.c = c;
        customer.SSN = SSN
	customer.amount = amount;
	customer.transaction = payment;
}

msgOpen(Customer c, int SSN, double amount, PersonAgent person){
	customer.c = c;
        customer.SSN = SSN;
	customer.amount = amount;
	customer.transaction = open;

        customer.mPerson = person;
}

msgRobbery(Customer c, int SSN, double amount){
	customer.c = c;
        customer.SSN = SSN;
	customer.amount = amount;
	customer.transaction = robbery;
}

msgLeaving(){
        guard.msgReadyToWork(this);
}
```

### Scheduler

```
if customer.state = deposit
	deposit();
if customer.state = loan;
	loan();
if customer.state = payment;
	payment();
if customer.state = open;
	open();
if customer.state = robbery
	robbery();
```

### Actions

```
deposit(){
	customer account.balance += customer.amount;
        customer.customer.msgHereIsBalance(balance);
}

loan(){
	if balance >= loan/2
            customer.customer.msgHereIsLoan(customer.amount)
        else
            customer.customer.msgHereIsLoan(0)
}

payment(){
	customer loan -= customer.amount
        customer.customer.msgHereIsLoan(0);
}

open(){
	accounts.add( new BankAccount(customer info) )
        customer.customer.msgHereIsBalance(customer.amount);
}

robbery(){
	customer account.balance += customer.amount;
        customer.customer.msgHereIsBalance(balance);
}
```
