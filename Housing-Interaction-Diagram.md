## Normative

| Message Number | Message                 | Parameters                         | [Sender] | [Recipient]        |
| -------------- | ----------------------- | ---------------------------------- | -------- | ------------------ |
| 1.             | msgIWouldLikeToLiveHere | HousingRenter, Cash, SSN of Renter | Renter   | Landlord           |
| 2.             | msgApplicationAccepted  | House                              | Landlord | Renter             |
| 3.             | msgRentDue              | Landlord SSN, Total                | Landlord | Renter             |
| 4.             | msgSendPayment          | Person SSN, Landlord SSN, Amount   | Renter   | Bank Master Teller |
| 5.             | msgHereIsPayment        | SSN of Renter, Amount              | Bank     | Landlord           |

## Non-Norm 1 - Housing Request Denied

| Message Number | Message                 | Parameters                  | [Sender] | [Recipient] |
| -------------- | ----------------------- | --------------------------- | -------- | ----------- |
| 1.             | msgIWouldLikeToLiveHere | Person, Cash, SSN of Renter | Renter   | Landlord    |
| 2.             | msgApplicationDenied    |                             | Landlord | Renter      |

## Non-Norm 2 - Renter Does Not Pay

| Message Number | Message                 | Parameters                       | [Sender] | [Recipient] |
| -------------- | ----------------------- | -------------------------------- | -------- | ----------- |
| 1.             | msgIWouldLikeToLiveHere | Person, Cash, SSN of Renter      | Renter   | Landlord    |
| 2.             | msgApplicationAccepted  | House                            | Landlord | Renter      |
| 3.             | msgRentDue              | Landlord SSN, Total              | Landlord | Renter      |
| 4.             | msgOverdueNotice        | Landlord SSN, Total              | Landlord | Renter      |
| 4.             | msgSendPayment          | Person SSN, Landlord SSN, Amount | Renter   | Bank        |
| 5.             | msgHereIsBankStatement  | SSN of Renter, Amount            | Bank     | Landlord    |

## Non-Norm 3 - Renter Does Not Pay, Must Be Evicted

| Message Number | Message                 | Parameters                  | [Sender] | [Recipient] |
| -------------- | ----------------------- | --------------------------- | -------- | ----------- |
| 1.             | msgIWouldLikeToLiveHere | Person, Cash, SSN of Renter | Renter   | Landlord    |
| 2.             | msgApplicationAccepted  | House                       | Landlord | Renter      |
| 3.             | msgRentDue              | Landlord SSN, Total         | Landlord | Renter      |
| 4.             | msgOverdueNotice        | Landlord SSN, Total         | Landlord | Renter      |
| 5.             | msgEviction             |                             | Landlord | Renter      |

## Housing Classes

    class CityHouse {
        int mHouseNum;
        int xLocation, yLocation;
        double mRent;
        HousingRenter mOccupant;
        HousingType type;
    }
