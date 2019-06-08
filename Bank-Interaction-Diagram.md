## Normative 1

| Message Number | Message          | Parameters        | [Sender] | [Recipient] |
| -------------- | ---------------- | ----------------- | -------- | ----------- |
| 1a.            | msgNeedService   | Customer          | Customer | Guard       |
| 2 .            | msgReadyToWork   | Teller            | Teller   | Guard       |
| 3.             | msgGoToTeller    | Teller            | Guard    | Customer    |
| 4a.            | msgDeposit       | Customer, amount  | Customer | Teller      |
| 4b.            | msgApplyLoan     | Customer, amount  | Customer | Teller      |
| 4c.            | msgMakePayment   | Customer, amount  | Customer | Teller      |
| 4d.            | msgOpenAccount   | Customer, amount  | Customer | Teller      |
| 5a.            | msgHereIsBalance | balance           | Teller   | Customer    |
| 5b.            | msgHereIsLoan    | loan, transaction | Teller   | Customer    |
| 6.             | msgLeaving       |                   | Customer | Teller      |
| 0.             | msgOffWork       | Teller            | Teller   | Guard       |

## Normative 2

| Message Number | Message             | Parameters                     | [Sender]     | [Recipient]  |
| -------------- | ------------------- | ------------------------------ | ------------ | ------------ |
| 1.             | msgSendPayment      | senderSSN, receiverSSN, amount | PersonAgent  | MasterTeller |
| 2.             | msgHereIsPayment    | senderSSN, amount              | MasterTeller | PersonAgent  |
| 3.             | msgOverdrawnAccount | loan                           | MasterTeller | PersonAgent  |

## Non-Norm 1 - Robbery

| Message Number | Message          | Parameters       | [Sender] | [Recipient] |
| -------------- | ---------------- | ---------------- | -------- | ----------- |
| 1.             | msgRobbery       | Customer, amount | Customer | Teller      |
| 2.             | msgHereIsBalance | balance          | Teller   | Customer    |
| 3.             | msgRobberAlert   | Customer         | Teller   | Guard       |
| 4.             | msgStopRobber    |                  | Guard    | Customer    |
