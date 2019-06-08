### BankMasterTellerRole extends BaseRole implements BankMasterTeller

### Data

```
Map  <Integer, Integer> accountIndex;
List <BankAccount> accounts;
List <BankTransaction> transactions;
```

### Messages

```
msgSendPayment(int senderSSN, int receiverSSN, double amount){
    transactions.add(new BankTransaction(senderSSN, receiverSSN, amount));
}
```

### Scheduler

```
for BankTransaction t in transactions:
    processTransaction(t);
    transactions.remove(t);
```

### Actions

```
processTransaction(BankTransaction t){
    if sender.balance < t.amount:
        excess = t.amount - sender.balance;
        sender.balance = 0;
        sender.loan = excess;
        sender.person.msgOverdrawnAccount(excess);
    else:
        sender.balance -= t.amount;
    receiver.balance += t.amount;
    receiver.person.msgHereIsPayment(t.sender, t.amount);
}
```
