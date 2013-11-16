##Normative

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1a. | msgNeedService	| Customer		| Customer	| Guard
1b. | msgReadyToWork 	| Teller 		| Teller 	| Guard
2.  | msgReadyForNext 	| Teller 		| Teller 	| Guard
3.  | msgGoToTeller 	| Teller 		| Guard 	| Customer
4a. | msgDeposit	| Customer, amount	| Customer 	| Teller
4b. | msgApplyLoan	| Customer, amount	| Customer 	| Teller
4c. | msgMakePayment	| Customer, amount	| Customer	| Teller
4d. | msgOpenAccount	| Customer, amount	| Customer	| Teller
5a. | HereIsBalance	| balance		| Teller	| Customer
5b. | HereIsLoan	| loan, transaction	| Teller	| Cusotmer

0.  | msgOffWork | Teller | Teller | Guard

##Non-Norm 1 - Robbery

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | msgRobbery 	| Customer, amount 	| Customer | Teller
2. | msgHereIsBalance	| balance		| Teller   | Customer
3. | msgRobberAlert	| Customer		| Teller   | Guard

##Non-Norm 2 - Account Error (doesn't exist or already exists)

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | [Transaction Msg]	| N/A		| Customer | Teller
2. | msgAccountError	| N/A		| Teller   | Customer