Implements [[RestaurantBaseInterface|RestaurantBaseInterface]]

### Data

> See RestaurantBaseInterface

### Main Method

```
public void setPerson(Person person) {
    switch (RestaurantID) {
        // See RestaurantBaseRole for values of X
        case X:
            subRole = new TeamMemberXHostRole(super.mPerson);
            TeamMemberXRestaurant.host = (TeamMemberXHostRole) subRole;
    }
}
```
