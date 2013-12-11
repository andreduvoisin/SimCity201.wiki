###Data

    Role subRole
    int restaurantID
	int DEFAULT_FOOD_QTY
	AlertTag mAlertTag
	int totalCooks
	
###Methods
    
Based on the restaurant a PersonAgent is assigned, a proper Cook Role is located and assigned.

    setPerson(Person person) 
		super.mPerson = person
        switch(restaurantID)
            case 0: // Andre
				mAlertTag = AlertTag.R0;
				//Used to display traces in the control panel
                subRole = new AndreCookRole(super.mPerson, this);
                //Obtains the empty, already instantiated Cook role in this team member's restaurant
                if(AndreRestaurant.cook == null) {
					AndreRestaurant.addCook((AndreCookRole) subRole);
				else
					subRole = AndreRestaurant.cook;
				//If there isn't an instance of an AndreRestaurant.cook then the subRole will switch to AndreCookRole. Otherwise
				//the subRole will become the already existing AndreRestaurant.cook
                
            case 1: // Chase
            case 2: // Jerry
            case 3: // Maggi
            case 4: // David
            case 5: // Shane
            case 6: // Angelica
            case 7: // Rex

Since roles are instantiated without people by the SortingHat and ConfigParer, a setPerson method is needed to activate this role with a real PersonAgent

