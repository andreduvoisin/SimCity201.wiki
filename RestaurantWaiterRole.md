Implements [[RestaurantBaseInterface|RestaurantBaseInterface]]

### Data

> See RestaurantBaseInterface

```
int WaiterType;  // Normal (1) or shared (0)
```

### Main Method

```
setPerson(Person person) {
    switch (RestaurantID) {
    // See RestaurantBaseRole for values of X
        case X:
            if (WaiterType == 1) {
                subRole = new TeamMemberXWaiterRole(super.mPerson);
                TeamMemberXRestaurant.addPerson(subRole);
            }
            else if (WaiterType == 0) {
                subRole = new TeamMemberXSharedWaiterRole(super.mPerson);
                TeamMemberXRestaurant.addPerson(subRole);
            }
    }
}
```
