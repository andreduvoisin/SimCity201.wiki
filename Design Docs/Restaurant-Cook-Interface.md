```
MarketCookCustomer for SimCity Market agents. Needed as an interface for restaurant cook so that the cooks 
can place orders.

	msgCannotFulfillItems(MarketOrder o, Map<EnumItemType,Integer> cannotFulfill)
	//Implemented in by the Cook to determine which items in the Order cannot be bought from the market
	
	msgHereIsCookOrder(MarketOrder o)
	//Implemented in by the Cook to recieve the an order from the market
	
	setMarketCashier(int n)
	//Implemented in by the Cook to set a Cashier for the market that it will interact with 
```