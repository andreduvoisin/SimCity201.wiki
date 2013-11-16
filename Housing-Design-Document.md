#Housing Interaction Diagram

##Normative

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | msgIWouldLikeToLiveHere | Person, Credit Score | Renter | Landlord
2. | msgApplicationAccepted | House | Landlord| Renter
3. | msgRentDue | Landlord, Total | Landlord| Renter
4. | msgSendPayment | Person, Landlord, Amount | Renter | Bank
5. | msgHereIsBankStatement | SSN of Renter, Amount | Bank | Landlord

##Non-Norm 1 - Housing Request Denied

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | msgIWouldLikeToLiveHere | Person, Credit Score | Renter | Landlord
2. | msgApplicationDenied |  | Landlord| Renter

##Non-Norm 2 - Renter Does Not Pay

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | msgIWouldLikeToLiveHere | Person, Credit Score | Renter | Landlord
2. | msgApplicationAccepted | House | Landlord| Renter
3. | msgRentDue | Landlord, Total | Landlord| Renter
4. | msgOverdueNotice | Landlord, Total | Landlord| Renter
4. | msgSendPayment | Person, Landlord, Amount | Renter | Bank
5. | msgHereIsBankStatement | SSN of Renter, Amount | Bank | Landlord

##Non-Norm 3 - Renter Does Not Pay, Must Be Evicted

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | msgIWouldLikeToLiveHere | Person, Credit Score | Renter | Landlord
2. | msgApplicationAccepted | House | Landlord| Renter
3. | msgRentDue | Landlord, Total | Landlord| Renter
4. | msgOverdueNotice | Landlord, Total | Landlord| Renter
5. | msgEviction | | Landlord| Renter

##Housing Classes

    class House {
        int x, y location //for animating
        final double rent
        Person occupant 
    } 


