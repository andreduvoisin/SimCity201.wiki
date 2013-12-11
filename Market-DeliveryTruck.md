##Data
```
List<MarketOrder> mDeliveries;
enum DeliveryTruckStatus {READY, DELIVERING, WAITING}
DeliveryTruckStatus mStatus;
```

##Messages
```
msgDeliverOrderToCook(Order o) {
	mDeliveries.add(o);
	o.mEvent = EnumOrderEvent.TOLD_TO_DELIVER;
}

msgAnimationAtRestaurant(Order o) {
	for(MarketOrder d : mDeliveries) {
			if(d.mRestaurantNumber == n)
			d.mEvent = EnumOrderEvent.READY_TO_DELIVER;
		}
}

msgAnimationAtMarket() {
	mStatus = EnumDeliveryTruckStatus.Ready;
}
```

##Scheduler
```
if ∃ delivery in mDeliveries ∈ delivery.mStatus = BEING_DELIVERED & delivery.mEvent = READY_TO_DELIVER
	delivery.mStatus = FULFILLING;
	deliverOrder(delivery);
if ∃ delivery in mDeliveries ∈ delivery.mStatus = DELIVERING & delivery.mEvent = TOLD_TO_DELIVER
	delivery.mStatus = BEING_DELIVERED
	goToDeliverOrder(delivery);
if mStatus = READY
	mStatus = WAITING;
	notifyCashier();
else
	DoGoToMarket();
```

##Actions
```
goToDeliverOrder(Order o) {
	DoGoToRestaurant(o.mRestaurantNumber);	//animation call
}

deliverOrder(Order o) {
	o.mPersonRole.msgHereIsCookOrder(o);
	mDeliveries.remove(o);
}

notifyCashier() {
	//To Be Implemented
```