Implements [[RestaurantBaseInterface|RestaurantBaseInterface]]

### Data

> See RestaurantBaseInterface

```
Map<EnumItemType, Integer> ItemInventory;
Map<EnumItemType, Integer> ItemsDesired;
Map<EnumItemType, Integer> CannotFulfill;
Map<EnumItemType, Boolean> HasCreatedOrder;
List<MarketOrder> Orders;
List<MarketInvoice> Invoices;
int BaseNeed = 5;
MarketCashier MarketCashier;
```

### Messages

```
msgCannotFulfillItems(MarketOrder o, Map<EnumItemType,Integer> cannotFulfill) {
    CannotFulfill = cannotFulfill;
    for (MarketOrder io : Orders) {
        if (io == o) {
            io.Event = RECEIVED_INVOICE;
            break;
        }
    }
}

msgHereIsCookOrder(MarketOrder o) {
    o.Event = RECEIVED_ORDER;
}
```

### Scheduler

```
marketPickAndExecuteAnAction() {
    for (MarketInvoice invoice : Invoices) {
        MarketOrder order = invoice.Order;
        if (order.Status == PAYING && order.Event == RECEIVED_INVOICE) {
            order.Status = PAID;
            processOrder(invoice);
        }
    }

    for (MarketOrder order : Orders) {
        if (order.Status == FULFILLING && order.Event == RECEIVED_ORDER) {
            order.Status = DONE;
            completeOrder(order);
        }
    }

    for (MarketOrder order : Orders) {
        if(order.Status == CARTED) {
            order.Status = PLACED;
            placeOrder(order);
        }
    }

    for (ItemType i : ItemsDesired.keySet()) {
        if (ItemsDesired.get(i) != 0) {
            createOrder();
        }
    }
}
```

### Actions

```
createOrder() {
    Map<ItemType,Integer> items = new HashMap<ItemType,Integer>();
    for(EnumItemType item : ItemsDesired.keySet()) {
        items.put(item, ItemsDesired.get(item));
        ItemsDesired.put(item, 0);
        HasCreatedOrder.put(item, true);
    }
    MarketOrder o = new MarketOrder(items, this);
    o.setRestaurantNumber(RestaurantID);
    Orders.add(o);
}

placeOrder(MarketOrder o) {
    int m;
    if (MarketCashier == null) {
        m = (int) (Math.random() % 2);
        MarketCashier = ContactList.sMarketList.get(m).mCashier;
    }
    MarketCashier.msgOrderPlacement(o);
    RestaurantCashierRole restaurantCashier = null;

    switch(RestaurantID) {
        // See RestaurantBaseInterface for values of X
        case X:
            restaurantCashier = TeamMemberXRestaurant.cashier.mRole;
    }
    restaurantCashier.msgPlacedMarketOrder(o, MarketCashier);
}

processOrder(MarketInvoice i) {
    for (ItemType item : CannotFulfill.keySet()) {
        ItemsDesired.put(item, ItemsDesired.get(item)+CannotFulfill.get(item));
        HasCreatedOrder.put(item, false);
    }
}

completeOrder(MarketOrder o) {
    for (ItemType item : o.Items.keySet()) {
        ItemInventory.put(item, ItemInventory.get(item)+o.Items.get(item));
    }
    Orders.remove(o);
}
```
