###Data

    Role subRole
    int restaurantID
	int totalHosts 
	
###Methods
    
Based on the restaurant a PersonAgent is assigned, a proper Host Role is located and assigned.

    setPerson(Person person) 
		super.mPerson = person
        switch(restaurantID)
            case 0: // Andre
                subRole = new AndreHostRole(super.mPerson)
				//SubRole becomes an instance of a HostRole 
				if(AndreRestaurant.host == null)
					AndreRestaurant.host = (AndreHostRole) subRole
				else
					subRole = AndreRestaurant.host
                //If there isn't an instance of an AndreRestaurant.host then the subRole will switch to AndreHostRole. Otherwise
				//the subRole will become the already existing AndreRestaurant.host
            //Each subsequential case follows the above example for each of the different restaurants
			case 1: // Chase
            case 2: // Jerry
            case 3: // Maggi
            case 4: // David
            case 5: // Shane
            case 6: // Angelica
            case 7: // Rex

Since roles are instantiated without people by the SortingHat and ConfigParer, a setPerson method is needed to activate this role with a real PersonAgent

    setPerson(Person person)
        super.mPerson = person;

Searches the ContactList for the coordinates for the specified restaurant
	
	Location getLocation()
		return ContactList.cRESTAURANT_LOCATIONS.get(mRestaurantID)