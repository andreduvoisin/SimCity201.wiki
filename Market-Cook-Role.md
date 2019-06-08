## Data

```
RestaurantCashierRole mRestaurantCashier;		//from restaurantCookRole
Map<EnumItemType, Integer> mItemInventory;			//from restaurantCookRole
Map<EnumItemType, Integer> mItemsDesired;			//from restaurantCookRole

Map<EnumItemType, Integer> mCannotFulfill;

List<MarketOrder> mOrders;
List<MarketInvoice> mInvoices;

MarketCashierRole mMarketCashier;	//market cashier for this specific market
```

## Messages

```
msgInvoiceToPerson(Map<EnumItemType, Integer> cannotFulfill, MarketInvoice invoice) {
	mInvoices.add(invoice);
	mCannotFulfill = cannotFulfill;
	invoice.mOrder.mEvent = RECEIVED_INVOICE;
}

msgHereIsCookOrder(MarketOrder o) {
	o.mStatus = RECEIVED_ORDER;
}
```

## Scheduler

```
if ∃ order in mOrders ∈ order.mStatus = PAYING & order.mEvent = RECEIVED_INVOICE
	then invoice.mOrder.mStatus = PAID;
	payAndProcessOrder(invoice);
if ∃ order in mOrders ∈ order.mStatus = FULFILLING & order.mEvent = RECIEVED_ORDER
	then order.mStatus = DONE;
	completeOrder(order);
if ∃ order in mOrders ∈ order.mStatus = CARTED
	then order.mStatus = PLACED;
	placeOrder(order);
if ∃ item in mItemsDesired ∈ mItemsDesired.get(item) != 0
	then createOrder();
```

## Actions

```
createOrder() {
	Order o = new Order(mItemsDesired, CARTED);		//copy of mItemsDesired

	foreach item in mItemsDesired
		mItemsOrdered.get(item) += mItemsDesired.get(item);
		mItemsDesired.get(item) = 0;

	mOrders.add(i.o);
}

placeOrder(Order o) {
	mMarketCashier.msgOrderPlacement(o);
}

payAndProcessOrder(Invoice i) {
	i.mPayment = i.mTotal;
	ContactList.SendPayment(mPerson.getSSN(), i.marketBankNumber, i.mPayment)
	if ∃ item in cannotFulfill
		then mItemsDesired.get(item) += cannotFulfill.get(item);
	mMarketCashier.msgPayingForOrder(i);
	mInvoices.remove(i);
}

completeOrder(Order o) {
	foreach item in o.mItems
		mItemInventory.put(item, mItemInventory.get(item)+o.mItems.get(item));

}
```
