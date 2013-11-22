##Data
```
List<MyDelivery> mDeliveries;
Map<MarketCookAgent, String> mRestaurants;		//restaurant namea

enum DeliveryTruckStatus {READY, DELIVERING, WAITING}
DeliveryTruckStatus mStatus;
```

##Messages
```
msgDeliverOrderToCook(Order o) {
	mDeliveries.add(o);
	o.mEvent= XXXXXXXXXXXXXXXXXXXX;
	mStatus = DELIVERING;
}

msgAnimationAtRestaurant(Order o) {
	o.mEvent = TOLD_TO_DELIVER;
}

msgAnimationAtMarket() {
	mStatus = READY;
}
```

##Scheduler
```
if ∃ delivery in mDeliveries ∈ delivery.mStatus = ORDERING & delivery.mEvent = XXXXXXXXXXXXXXXXXXXX
	delivery.mStatus = DELIVERING;
	goToDeliverOrder(delivery);
if ∃ delivery in mDeliveries ∈ delivery.mStatus = DELIVERING & delivery.mEvent = TOLD_TO_DELIVER
	delivery.mStatus = FULFILLING;
if mStatus = READY
	mStatus = WAITING;
	notifyCashier();
else
	DoGoToMarket();
```

##Actions
```
goToDeliverOrder(Order o) {
	DoGoToRestaurant(mRestaurants.get(o.mPersonRole));	//animation call
}

deliverOrder(Order o) {
	o.mPersonRole.msgHereIsCookOrder(o);
	mDeliveries.remove(o);
}
```