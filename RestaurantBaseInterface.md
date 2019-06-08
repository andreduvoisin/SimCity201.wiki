### Data

```
Role subRole;
int restaurantID;
```

Implemented by

- [[RestaurantCashierRole|RestaurantCashierRole]]
- [[RestaurantCookRole|RestaurantCookRole]]
- [[RestaurantCustomerRole|RestaurantCustomerRole]]
- [[RestaurantHostRole|RestaurantHostRole]]
- [[RestaurantWaiterRole|RestaurantWaiterRole]]

### Main Method

An appropriate Role from the appropriate Restaurant is assigned.

```
setRestaurant(int restaurantID) {
    switch (restaurantID) {
        // X: 0 = Andre, 1 = Chase, 2 = Jerry, 3 = Maggi, 4 = David, 5 = Shane, 6 = Angelica, 7 = Rex
        // Y: type of Role (Cashier, Cook, Customer, Host, or Waiter)
        case X:
            subRole = new TeamMemberXRoleTypeYRole(super.mPerson, this);
            if (TeamMemberXRestaurant.RoleTypeY == null) {
                TeamMemberXRestaurant.RoleTypeY = subRole;
            }
            else {
                subRole = TeamMemberXRestaurant.RoleTypeY;
            }
    }
}
```
