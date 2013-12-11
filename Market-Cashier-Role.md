###Data
```
EnumMarketType mMarketType;
Map<EnumItemType, Integer> mInventory;
List<MarketWorker> mWorkers;
static int mWorkerIndex;
int mBankAccount;
int mMarketID;
MarketCashierGui mGui;

List<MarketOrder> mOrders;
List<MarketInvoice> mInvoices;
MarketDeliveryTruck mDeliveryTruck;
```

###Messages
```
msgOrderPlacement(MarketOrder order){
	mOrders.add(order);
	order.mEvent = ORDER_PLACED;
}

msgPayingForOrder(MarketInvoice invoice){
	if invoice.mTotal = invoice.mPayment:
		invoice.mOrder.mEvent = ORDER_PAID;
}
```

###Scheduler
```
boolean pickAndExecuteAnAction(){
	
	//notify customer if an order has been placed
	if mOrders.size > 0:
		for (MarketOrder iOrder : mOrders){
			if iOrder.mStatus = PLACED) && iOrder.mEvent = ORDER_PLACED:
				iOrder.mStatus = EnumOrderStatus.PAYING;
				processOrderAndNotifyPerson(iOrder);
		}		
			
                
        for (MarketOrder iOrder : mOrders) {
			if iOrder.mStatus = PAID && iOrder.mEvent = ORDER_PAID:
				iOrder.mStatus = EnumOrderStatus.ORDERING;
				fulfillOrder(iOrder);
		}
		
		
}
```

###Actions
```
void processOrderAndNotifyPerson(MarketOrder order){
    Map<EnumItemType, Integer> cannotFulfill;
    int cost = 0;
    //set cost
    for (EnumItemType item : order.mItems.keySet()){
        if mInventory.item < order.mItems.item {
            cannotFulfill.put(item, order.mItems.get(item) - mInventory.get(item) );
            mInventory.put(item, 0);
            cost += getPrice(item) * mInventory.get(item)
        }
        else {
            mInventory.put(item, mInventory.get(item) - order.mItems.get(item) )
            cost += getPrice(item) * order.mItems.get(item)
            Role personRole = order.mPersonRole;
            MarketInvoice invoice = new MarketInvoice(order, cost, mBankAccount);
        }
        else if (personRole is a Cook) {
            order.mDeliveryTruck = getMarketDeliveryTruck()
            RestaurantCookInterface cook = order.mPersonRole
            cook.msgInvoiceToPerson(cannotFulfill, invoice);
        }
        else if (personRole is a Customer) {
            MarketCustomer customer = order.mPersonRole
            customer.msgInvoiceToPerson(cannotFulfill, invoice)
        }
    }
}

void fulfillOrder(Order order){
	order.mWorker = mWorkers.get(mWorkerIndex++ % mNumWorkers); 
	order.mWorker.msgFulfillOrder(order);
}
```