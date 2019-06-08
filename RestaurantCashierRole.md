Implements [[RestaurantBaseInterface|RestaurantBaseInterface]]

### Data

> See RestaurantBaseInterface

### Messages

Each Restaurant's cashiers interact with the same two markets; each cashier sends and receives the same messages.

```
msgPlacedMarketOrder(MarketOrder o, MarketCashier c) {
    MarketBills.add(new MarketBill(o, c);
}

msgInvoiceToPerson(Map<EnumItemType, Integer> cannotFulfill, MarketInvoice invoice) {
    for (MarketBill b : MarketBills) {
        b.Status = PAYING;
        b.Invoice = invoice;
        b.CannotFulfill = cannotFulfill;
    }
}
```

### Scheduler

Each Restaurant's cashiers pay the Market cashiers; there is a dedicated scheduler to handle this.

```
marketPickAndExecuteAnAction() {
    for (MarketBill b : mMarketBills) {
        if (b.Status == PAYING) {
            b.Order.Status = PAID;
            verifyAndPayMarketInvoice(b);
        }
    }
}
```

### Actions

```
void verifyAndPayMarketInvoice(MarketBill b) {
    MarketOrder o = b.Order;
    MarketInvoice i = b.Invoice;
    Map<ItemType, Integer> cf = b.CannotFulfill;

    for(ItemType type : o.Items) {
        int orderNum = o.Items.get(type)
        int billNum = i.Order.Items.get(type) + cf.get(type)
        if(orderNum != billNum) {
            // Invoice is invalid
            MarketBills.remove(b)
            return;
        }
    }

    i.Payment = i.Total;
    ContactList.SendPayment(getSSN(), i.MarketBankNumber, i.Total);
    b.MarketCashier.msgPayingForOrder(i);
    MarketBills.remove(b);
}
```
