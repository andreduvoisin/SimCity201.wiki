## Data

```
List<MarketOrder> mOrders;
```

## Messages

```
msgFulfillOrder(MarketOrder o) {
	mOrders.add(o);
	o.mEvent = ORDER_PAID;
}

msgOrderFulfilled(MarketOrder o) {				//from animation
	if(o.mPersonRole = instanceOf(MarketCustomerRole))
		then o.mEvent = TOLD_TO_FULFILL;
	else
		then o.mEvent = TOLD_TO_SEND;
}
```

## Scheduler

```
if ∃ order in mOrders ∈ order.mStatus = PAID & order.mEvent = ORDER_PAID
	then o.mStatus = ORDERING;
	processOrder(order);
if ∃ order in mOrders ∈ order.mStatus = ORDERING & order.mEvent = TOLD_TO_FULFILL
	then o.mStatus = FULFILLING;
	fulfillOrder(order);
if ∃ order in mOrders ∈ order.mStatus = ORDERING & order.mEvent = TOLD_TO_SEND
	then o.mStatus = DELIVERING;
	sendOrder(order);
DoGoToHomePosition();
```

## Actions

```
processOrder(MarketOrder o) {
	DoFulfillOrder(o);						//animation call
}

fulfillOrder(MarketOrder o) {
	DoGoToFront();							//animation call
	o.mPersonRole.msgHereIsCustomerOrder(o);
	mOrders.remove(o);
}

sendOrder(MarketOrder o) {
	DoGoToDeliveryTruck(o.mDeliveryTruck);	//animation call
	o.mDeliveryTruck.msgDeliverOrderToCook(o);
	mOrders.remove(o);
}
```
