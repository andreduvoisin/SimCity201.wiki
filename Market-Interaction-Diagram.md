| Message Number | Message                | Parameters                  | [Sender]      | [Recipient]   |
| -------------- | ---------------------- | --------------------------- | ------------- | ------------- |
| 1.             | msgOrderPlacement      | Order                       | Customer/Cook | Cashier       |
| 2.             | msgInvoiceToPerson     | Map<Item, Integer>, Invoice | Cashier       | Customer/Cook |
| 3.             | msgPayingForOrder      | Invoice                     | Customer/Cook | Cashier       |
| 4.             | msgFulfillOrder        | Order                       | Cashier       | Worker        |
| 5a.            | msgHereIsCustomerOrder | Order                       | Worker        | Customer      |
| 6a.            | (action: remove order) |                             | Customer      |
| 5b.            | msgDeliverOrderToCook  | Order                       | Worker        | DeliveryTruck |
| 6b.            | msgHereIsCookOrder     | Order                       | DeliveryTruck | Cook          |
| 7b.            | (action: remove order) |                             | Cook          |
| 8b.            | msgDeliveryTruckReady  |                             | DeliveryTruck | Cashier       |

### Finite State Machine

| Message Number | Original OrderStatus | OrderEvent       | New OrderStatus | Message                |
| -------------- | -------------------- | ---------------- | --------------- | ---------------------- |
| 1.             | CARTED               | 1                | PLACED          | msgOrderPlacement      |
| 2.             | PLACED               | ORDER_PLACED     | PAYING          | msgInvoiceToPerson     |
| 3.             | PAYING               | RECEIVED_INVOICE | PAID            | msgPayingForOrder      |
| 4.             | PAID                 | ORDER_PAID       | ORDERING        | msgFulfillOrder        |
| 5a.            | ORDERING             | TOLD_TO_FULFILL  | FULFILLING      | msgHereIsCustomerOrder |
| 6a.            | FULFILLING           | RECEIVED_ORDER   | DONE            | (action: remove order) |
| 5b.            | ORDERING             | TOLD_TO_SEND     | DELIVERING      | msgDeliverOrderToCook  |
| 6b.            | DELIVERING           | TOLD_TO_DELIVER  | FULFILLING      | msgHereIsCookOrder     |
| 7b.            | FULFILLING           | RECEIVED_ORDER   | DONE            | (action: remove order) |

### Classes

#### Item

    static enum EnumItemType = new enum {item possibilities}
    static Map<Item, Integer> sPrices;

#### Order

    static enum EnumOrderStatus {CARTED, PLACED, PAYING, PAID, PAYMENT_RECEIVED, ORDERING, DELIVERING, DONE};
    EnumOrderStatus mStatus;
    static enum EnumOrderEvent {ORDER_PLACED, RECEIVED_INVOICE, ORDER_PAID, TOLD_TO_FULFILL, TOLD_TO_SEND, TOLD_TO_DELIVER, ORDER_READY};
    EnumOrderEvent mEvent;
    Map<Item, Integer> mItems;
    Role mPersonRole;
    Worker mWorker;
    Cashier mCashier;
    DeliveryTruck mDeliveryTruck;

#### Invoice

    Order mOrder;
    final int mTotal;
    int mPayment;
    boolean mPaid; //signed by the cashier
