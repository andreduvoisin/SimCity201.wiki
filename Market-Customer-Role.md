##Data
```
//mCash inherited from Person
Map<EnumItemType, Integer> mItemInventory; //personal inventory
Map<EnumItemType, Integer> mItemsDesired; //not ordered yet
Map<EnumItemType, Integer> mCannotFulfill

List<MarketOrder> mOrders;
List<MarketInvoice> mInvoices;

Cashier mCashier;
int mMarketID;
int mMarketToOrderFrom = 0; //TODO: use for market switching % Market.getNumMarkets
```

##Messages
```
	void msgInvoiceToPerson(Map<EnumItemType, Integer> cannotFulfill, MarketInvoice invoice){
		mInvoices.add(invoice);
		mCannotFulfill = cannotFulfill;
		invoice.mOrder.mEvent = RECEIVED_INVOICE;
	}

	void msgHereIsCustomerOrder(Order order){
		order.mEvent = RECEIVED_ORDER;
	}
```

##Scheduler
```
boolean pickAndExecuteAnAction(){

	/for(MarketInvoice invoice : mInvoices) {
			MarketOrder order = invoice.mOrder;
			if order.mStatus = PAYING && order.mEvent = RECEIVED_INVOICE: 
				order.mStatus = PAID;
				payAndProcessOrder(invoice);
			
		}
		for(MarketOrder order : mOrders) {
			if order.mStatus = FULFILLING && order.mEvent = RECEIVED_ORDER:
				order.mStatus = ]DONE;
				completeOrder(order);
		}
		for(MarketOrder order : mOrders) {
			iforder.mStatus = CARTED:
				order.mStatus = PLACED;
				placeOrder(order);
		}
		//check efficiency of method
		for(EnumItemType iType : mItemsDesired.keySet()) {
			if mItemsDesired.get(iType) != 0:
				createOrder();
		}
}
```

##Actions
```
void CreateOrder(){
	HashMap<EnumItemType,Integer> items = new HashMap<EnumItemType,Integer>();
		for(EnumItemType iItemType : mItemsDesired.keySet()) {
			items.put(iItemType,mItemsDesired.get(iItemType));
			mItemsDesired.put(iItemType,0);
		}
	MarketOrder order = new MarketOrder(items, this);		
	mOrders.add(order);
}

void placeOrder(Order order){
	mCashier.msgOrderPlacement(order);
}

void payAndProcessOrder(Order order){
	invoice.mPayment += invoice.mTotal;
		ContactList.SendPayment(mPerson.SSN, invoice.mMarketBankNumber, invoice.mPayment);
		
		for(EnumItemType item : mCannotFulfill.keySet()) {
			mItemsDesired.put(item, mItemsDesired.get(item)+mCannotFulfill.get(item));
		}
		
		mCashier.msgPayingForOrder(invoice);
		mInvoices.remove(invoice);
}

void completeOrder(Order order){
	for(EnumItemType item : order.mItems.keySet()) {
			mItemInventory.put(item, mItemInventory.get(item)+order.mItems.get(item));
		}
		DoLeaveMarket();
}

void DoLeaveMarket() {
	mGui.DoLeaveMarket();
	try {
		inTransit.acquire();
	}
	catch (InterruptedException e) {
		e.printStackTrace();
	}
		
	mPerson.msgRoleFinished();
	mPerson.assignNextEvent();
}
```