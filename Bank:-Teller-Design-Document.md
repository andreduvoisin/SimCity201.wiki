# Bank Teller Design Document
## Teller extends Role
### Data
```
class Account{
	int ID;
	string name;
	double loan = 0;
	double balance = 0;
}
//Bank Database//
static List<Account> accounts;
class myCustomer{
	Customer c;
	double amount;
	State state;
	{none, deposit, open, loan, payment, robbery}
}
//Gui Coordinate//
int location;

//Agent Correspondents//
Guard mguard;
myCustomer mcustomer;

```
### Messages
```
msgDeposit(Customer c, double amount){
	customer.c = c;
	customer.amount = amount;
	customer.state = deposit;
}

msgApplyLoan(Customer c, double amount){
	customer.c = c;
	customer.amount = amount;
	customer.state = loan;
}

msgMakePayment(Customer c, double amount){
	customer.c = c;
	customer.amount = amount;
	customer.state = payment;
}

msgOpenAccount(Customer c, double amount){
	customer = c;
	customer.amount = amount;
	customer.state = open;
}

msgRobbery(Customer c, double amount){
	customer = c;
	customer.amount = amount;
	customer.state = robbery;
}
```
### Scheduler
```
if customer.state = deposit
	Deposit(customer);
if customer.state = loan;
	ProcessLoan(customer);
if customer.state = payment;
	MakePayment(customer);
if customer.state = open;
	OpenAccount(customer);
if customer.state = robbery
	Robbery(customer);

//place c.state=none after action call
//to avoid possible race conditions/recall

```
### Actions
```
Deposit(myCustomer c){
	if there exists an account in accounts
	such that account.ID = c.c.ID:
		account.balance += c.amount;
		c.c.HereIsBalance(account.balance);
	else:
		c.c.AccountError();
	c.state = none;
}

ProcessLoan(myCustomer c){
	if there exists an account in accounts
	such that account.ID = c.c.ID:
		if c.c.status > (riskThreshold) AND account.loan = 0:
			account.loan = c.amount;
			setTimer(c.c.HereIsLoan(account.loan, c.amount);
		else:
			setTimer(c.c.HereIsLoan(account.loan, 0);
	else:
		c.c.AccountError();
	c.state = none;
}

MakePayment(myCustomer c){
	if there exists an account in accounts
	such that account.ID = c.c.ID:
		account.loan -= c.amount;
		c.c.HereIsLoan(account.loan, 0);
	else:
		c.c.AccountError();
	c.state = none;
}

OpenAccount(myCustomer c){
	if there exists an account in accounts
	such that account.ID = c.c.ID:
		c.c.AccountError()
	else:
		accounts.add(new Account(c.c.name, c.c.ID, c.amount))
		c.c.HereIsBalance(account.balance)
	c.state = none;
}

Robbery(myCustomer c){
	c.c.HereIsBalance(null, c.amount);
	//essentially creates money out of nowhere
	//gives the robber the amount he/she wants
	//won't create inflation, criminal will be terminated
	if there exists an account in accounts
	such that account.ID = c.c.ID:
		accounts.remove(account)
	guard.robberAlert(c);
	c.state = none;
}
```