##Data
```
//mCash inherited from Person
Map<EnumItemType, Integer> mItemInventory; //personal inventory
Map<EnumItemType, Integer> mItemsDesired; //not ordered yet
Map<EnumItemType, Integer> mCannotFulfill

List<MarketOrder> mOrders;
List<MarketInvoice> mInvoices;

Cashier mCashier;

int mMarketToOrderFrom = 0; //TODO: use for market switching % Market.getNumMarkets
```

##Messages
```
	void msgInvoiceToPerson(Map<EnumItemType, Integer> cannotFulfill, MarketInvoice invoice){
		mInvoices.add(invoice);
		mCannotFulfill = cannotFulfill;
		invoice.mOrder.mEvent = EnumOrderEvent.RECEIVED_INVOICE;
	}

	void msgHereIsCustomerOrder(Order order){
		order.mEvent = EnumOrderEvent.RECEIVED_ORDER;
	}
```

##Scheduler
```
boolean pickAndExecuteAnAction(){

	/for(MarketInvoice invoice : mInvoices) {
			MarketOrder order = invoice.mOrder;
			if(order.mStatus == EnumOrderStatus.PAYING && order.mEvent == EnumOrderEvent.RECEIVED_INVOICE) {
				order.mStatus = EnumOrderStatus.PAID;
				payAndProcessOrder(invoice);
				return true;
			}
		}
		for(MarketOrder order : mOrders) {
			if(order.mStatus == EnumOrderStatus.FULFILLING && order.mEvent == EnumOrderEvent.RECEIVED_ORDER) {
				order.mStatus = EnumOrderStatus.DONE;
				completeOrder(order);
				return true;
			}
		}
		for(MarketOrder order : mOrders) {
			if(order.mStatus == EnumOrderStatus.CARTED) {
				order.mStatus = EnumOrderStatus.PLACED;
				placeOrder(order);
				return true;
			}
		}
		//check efficiency of method
		for(EnumItemType iType : mItemsDesired.keySet()) {
			if(mItemsDesired.get(iType) != 0) {
				createOrder();
				return true;
			}
		}

		return false;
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
	DoGoToMarket();
	mCashier.msgOrderPlacement(order);
}

void payAndProcessOrder(Order order){
	invoice.mPayment += invoice.mTotal;
		ContactList.SendPayment(mPerson.getSSN(), invoice.mMarketBankNumber, invoice.mPayment);
		
		for(EnumItemType item : mCannotFulfill.keySet()) {
			mItemsDesired.put(item, mItemsDesired.get(item)+mCannotFulfill.get(item));
		}
		
		mCashier.msgPayingForOrder(invoice);
		mInvoices.remove(invoice);
		DoWaitForOrder();
}

void completeOrder(Order order){
	for(EnumItemType item : order.mItems.keySet()) {
			mItemInventory.put(item, mItemInventory.get(item)+order.mItems.get(item));
		}
		DoLeaveMarket();
}
```