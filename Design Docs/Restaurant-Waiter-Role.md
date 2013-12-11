###Data

    Role subRole
    int restaurantID
	int mRestaurantID;
	int mWaiterType; // used to selected between shared data and regular waiter creation

###Methods
    
Based on the restaurant a PersonAgent is assigned, a proper Waiter Role is located and assigned.

    setRestaurant(int restaurantID) 
        switch(restaurantID)
            case 0: // Andre
			//The type of waiter is dependent upon what value of mWaiterType 
			if (mWaiterType == 1) 
                subRole = new AndreWaiterRole(super.mPerson)
                //Creates a new Waiter role in this team member's restaurant
                AndreRestaurant.addWaiter((AndreWaiterRole) subRole)
                //Adds the newly created waiter role to this team member's restaurant panel, 
                //where its GUI is created, it is added to the waiter list and it messages the Host
            else if (mWaiterType == 0) 
				subRole = new AndreSharedWaiterRole(super.mPerson)
				//Creates a new Shared Data Waiter role in this team member's restaurant
				AndreRestaurant.addSharedWaiter((AndreSharedWaiterRole) subRole)
				//Adds the newly created shared datat waiter role to this team member's restaurant panel, 
                //where its GUI is created, it is added to the waiter list and it messages the Host
			//The actions are the same for the subsequent restaurants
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