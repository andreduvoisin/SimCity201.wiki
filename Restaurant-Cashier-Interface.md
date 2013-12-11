Interface/functionality to allow restaurant cashiers to verify and pay for market orders placed by the cook.

     msgPlacedMarketOrder(MarketOrder o, MarketCashier c)
        //Implemented in each Restaurant Cashier Role to place an order to the market

     msgInvoiceToPerson(Map<EnumItemType,Integer> cannotFulfill, MarketInvoice invoice)
        //Implemented in each Restaurant Cashier Role to receive invoices from the market that include the map 
        of items in the order that cannot be fulfilled by the market and the actual market invoice