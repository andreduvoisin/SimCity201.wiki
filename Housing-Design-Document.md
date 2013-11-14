#Housing Interaction Diagram

##Normative

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | msgIWouldLikeToLiveHere | PersonAgent, Credit Score | Renter | Landlord/Owner
2. | msgApplicationAccepted | House | Landlord/Owner | Renter
3. | msgRentDue | Landlord/Owner, Total | Landlord/Owner | Renter
4. | msgSendPayment | PersonAgent, Landlord/Owner, Amount | Renter | Bank
5. | msgHereIsBankStatement | SSN of Renter, Amount | Bank | Landlord/Owner

##Non-Norm 1 - Housing Request Denied

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | msgIWouldLikeToLiveHere | PersonAgent, Credit Score | Renter | Landlord/Owner
2. | msgApplicationDenied |  | Landlord/Owner | Renter

##Non-Norm 2 - Renter Does Not Pay

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | msgIWouldLikeToLiveHere | PersonAgent, Credit Score | Renter | Landlord/Owner
2. | msgApplicationAccepted | House | Landlord/Owner | Renter
3. | msgRentDue | Landlord/Owner, Total | Landlord/Owner | Renter
4. | msgOverdueNotice | Landlord/Owner, Total | Landlord/Owner | Renter
4. | msgSendPayment | PersonAgent, Landlord/Owner, Amount | Renter | Bank
5. | msgHereIsBankStatement | SSN of Renter, Amount | Bank | Landlord/Owner

##Non-Norm 3 - Renter Does Not Pay, Must Be Evicted

Message Number | Message | Parameters | [Sender] | [Recipient]
--- | --- | --- | --- | ---
1. | msgIWouldLikeToLiveHere | PersonAgent, Credit Score | Renter | Landlord/Owner
2. | msgApplicationAccepted | House | Landlord/Owner | Renter
3. | msgRentDue | Landlord/Owner, Total | Landlord/Owner | Renter
4. | msgOverdueNotice | Landlord/Owner, Total | Landlord/Owner | Renter
5. | msgEviction | | Landlord/Owner | Renter

##Housing Classes

    class House {
        int x, y location //for animating
        double rent
        PersonAgent occupant 
    } 


