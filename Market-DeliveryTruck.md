## Data

```
List<MarketOrder> mDeliveries;
enum DeliveryTruckStatus {READY, DELIVERING, WAITING}
DeliveryTruckStatus mStatus;
int mMarketID;
boolean atMarket = true;
```

## Messages

```
msgDeliverOrderToCook(Order o) {
	mDeliveries.add(o);
	o.mEvent =TOLD_TO_DELIVER;
}

msgAnimationAtRestaurant(Order o) {
	for(MarketOrder d : mDeliveries) {
			if d.mRestaurantNumber = n:
				d.mEvent =READY_TO_DELIVER;
		}
}

msgAnimationAtMarket() {
	mStatus = Ready;
}
```

## Scheduler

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

## Actions

```
goToDeliverOrder(Order o) {
	DoGoToRestaurant(o.mRestaurantNumber);	//animation call
}

deliverOrder(Order o) {
	o.mPersonRole.msgHereIsCookOrder(o);
	o.mStatus = FULFILLING;
	mDeliveries.remove(o);
}

void pickUpOrdersFromMarket() {
	DoGoToMarket();

	for(MarketOrder o : mPendingDeliveries) {
		mDeliveries.add(o);
	}
	mPendingDeliveries.clear();
}

void DoGoToRestaurant(int n) {
	atMarket = false;
	if mPerson instanceof PersonAgent:
		Location location = ContactList.cRESTAURANT_LOCATIONS.get(n);
		PersonAgent p = mPerson;
}

void DoGoToMarket() {
	atMarket = true;
		if mPerson  is an instance of PersonAgent:
			Location location = null;
		if mMarketID = 0:
			location = ContactList.cMARKET1_LOCATION;
		else
			location = ContactList.cMARKET2_LOCATION;
		PersonAgent p =  mPerson;

	}
}

notifyCashier() {
	//To Be Implemented
```
