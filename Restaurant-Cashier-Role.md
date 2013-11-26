Based on the restaurant a PersonAgent is assigned, a proper Cashier Role is located and assigned.

###Data

    Role subRole
    int restaurantID

###Methods
    
    setRestaurant(int restaurantID) 
        switch(restaurantID)
            case 0: // Andre
                subRole = AndreRestaurantPanel.getInstance().cashier;
                //Obtains the empty, already instantiated Cashier role in this team member's restaurant
                subRole.setPerson(super.mPerson)
                //Sets the PersonAgent in this role to the mPerson in this role (inherited from baserole), thereby making it active
            case 1: // Chase
            case 2: // Jerry
            case 3: // Maggi
            case 4: // David
            case 5: // Shane
            case 6: // Angelica
            case 7: // Rex

    setPerson(Person person)
        super.mPerson = person;
        //Since roles are instantiated without people by the SortingHat and ConfigParer, a setPerson method is needed to activate this role with a real PersonAgent