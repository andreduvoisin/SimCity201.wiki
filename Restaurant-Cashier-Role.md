###Data
```
Role subRole;
int restaurantID;
```

###Methods
Based on the restaurant a PersonAgent is assigned, a proper Cashier Role is located and assigned.
```
setRestaurant(int restaurantID) {
    switch (restaurantID) {
        // X: 0 = Andre, 1 = Chase, 2 = Jerry, 3 = Maggi, 4 = David, 5 = Shane, 6 = Angelica, 7 = Rex
        case X:
            subRole = new TeamMemberXCashierRole(super.mPerson, this);
            if (TeamMemberXRestaurant.cashier == null) {
                TeamMemberXRestaurant.cashier = subRole;
            }
            else {
                subRole = TeamMemberXRestaurant.cashier;
            }
    }
}
```

Each Restaurant's cashiers interact with the same two markets; each cashier sends the same messages.

	msgPlacedMarketOrder(MarketOrder o, MarketCashier c)
		synchronized(mMarketBills)
			mMarketBills.add(new MarketBill(o, c)
	//Adds the order sent from the market and adds it to the list of MarketBills along with the market's cashier
			

	msgInvoiceToPerson(Map<EnumItemType, Integer> cannotFulfill, MarketInvoice invoice)
		synchronized(mMarketBills)
			for(MarketBill b : mMarketBills)
				b.mStatus = EnumBillStatus.PAYING
				b.mInvoice = invoice
				b.mCannotFulfill = cannotFulfill
				stateChanged()
	//The market will send an invoice along with a map of all of the items in the order that cannot be fulfilled 
	//The invoice status is then changed to paying, which will trigger an action to pay the market cashier when the 
	//The Restaurant cashier's scheduler runs

The Restaurant Cashiers will all have to pay the Market Cashiers, therefore, there is a dedicated PickAndExecuteAnAction method to 
handle this 

	marketPickAndExecuteAnAction()
		synchronized(mMarketBills)
		for(MarketBill b : mMarketBills)
			if(b.mStatus == EnumBillStatus.PAYING)
				b.mOrder.mStatus = EnumOrderStatus.PAID;
				verifyAndPayMarketInvoice(b)
				return true
		//If there is a MarketBill in mMarketBills such that mStatus is PAYING, then set the status of the order to PAID and call the 
		//verifyAndPayMarketInvoice method that handles payments to the market
		
		return false
		//If there aren't any MarketBills in List MarketBills then return false

	verifyAndPayMarketInvoice(MarketBill b) 
		MarketOrder o = b.mOrder
		MarketInvoice i = b.mInvoice
		Map<EnumItemType, Integer> cf = b.mCannotFulfill
		//Creates a temporary MarketOrder, MarketInvoice, and CannotFulFill Map 
		
		//This finds which type of items are listed within the MarketBill and the specific number of each
		//The total price is then calculated and sent to the Bank along with the Cashier's SSN and the 
		//MarketBankNumber. The Market Cashier is then sent a message that the Restaurant Cashier is paying 
		//for the order.
		for(EnumItemType type : o.mItems.keySet()) 
			int orderNum = o.mItems.get(type)
			int billNum = i.mOrder.mItems.get(type) + cf.get(type)
			if(orderNum != billNum) 
				//message market that invoice is invalid
				mMarketBills.remove(b)
				return
			
		
		i.mPayment = i.mTotal
		ContactList.SendPayment(getSSN(), i.mMarketBankNumber, i.mTotal)
		b.mMarketCashier.msgPayingForOrder(i)
		
		synchronized(mMarketBills) 
			mMarketBills.remove(b)
			
		
Searches the ContactList for the coordinates for the specified restaurant
	
	Location getLocation()
		return ContactList.cRESTAURANT_LOCATIONS.get(mRestaurantID)