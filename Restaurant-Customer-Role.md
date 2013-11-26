###Data

    Role subRole
    int restaurantID

###Methods
    
Based on the restaurant a PersonAgent is assigned, a proper Customer Role is located and assigned.

    setRestaurant(int restaurantID) 
        switch(restaurantID)
            case 0: // David
                subRole =new DavidCustomerRole(super.mPerson)
                //Creates a new Customer role in this team member's restaurant
                DavidRestaurantPanel.getInstance().addCustomer((DavidCustomerRole)subRole);
                //Adds the newly created role to this team member's restaurant panel, where its GUI is created, it is added to the customer list, it is set to Hungry, and it messages the Host
            case 1: // Chase
            case 2: // Jerry
            case 3: // Maggi
            case 4: // Andre
            case 5: // Shane
            case 6: // Angelica
            case 7: // Rex

Since roles are instantiated without people by the SortingHat and ConfigParer, a setPerson method is needed to activate this role with a real PersonAgent

    setPerson(Person person)
        super.mPerson = person;