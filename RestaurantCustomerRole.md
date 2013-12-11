Implements [[RestaurantBaseInterface|RestaurantBaseInterface]]

###Data
> See RestaurantBaseInterface

###Main Method
```
setRestaurant(int restaurantID) {
    this.RestaurantID = restaurantID;
    switch (RestaurantID) {
        // See RestaurantBaseRole for values of X
        case X: // chase
            subRole = new TeamMemberXCustomerRole(super.mPerson);
            TeamMemberXRestaurant.addPerson(subRole);
    }
}
```