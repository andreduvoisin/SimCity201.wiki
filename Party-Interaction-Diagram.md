### Strategy

For our design, we gave PersonAgent events for parties:

```
INVITE1, INVITE2, RSVP1, RSVP2, PARTY
```

These were given to the person, and they could then throw parties by messaging other agents to add party events. In the processEvent() method, the person processes the event and responds, sends out invites, throws a party, or goes to the party as necessary. The events were stored in a SortedSet which would essentially give the person a calendar to follow, and they would only do events up until the current time (accessed from our static Time class). Overall, this gave our agents ways to schedule events for themselves and others based on time, and call them recurrently as needed.

```
planParty(int time){
  mEvents.add(new Event(Invite1, time));
  mEvents.add(new Event(Invite2, time+4));
  mEvents.add(new Event(Party, time+32));
}
throwParty(Event event){
  mPersonGui.DoGoToDestination(event.mLocation);
  mHouseRole.gui.setPresent();
  go to host house
  mHouseRole.gui.DoParty();
}
inviteToParty(){
  for all friends:
    Event party = new Event(Party, 24));
    Event rsvp = new Event(Rsvp1, -1));
    friend.msgAddEvent(rsvp);
    friend.msgAddEvent(party);
}
reinviteDeadbeats(){
  for list of attendees in party event:
    Event rsvp2 = new Event (Rsvp2, -1);
    friend.msgAddEvent(rsvp2);
}
respondToRSVP(){
  if party is during job shift:
    remove self from list of attendees;
  else:
    set self to true in attendee map;
}
```

### Classes

### #Event

```
	public enum EnumEventType {GET_CAR, JOB, EAT, DEPOSIT_CHECK, ASK_FOR_RENT, MAINTAIN_HOUSE,
		INVITE1, INVITE2, RSVP1, RSVP2, PARTY, BOARD_BUS, EXIT_BUS};

	EnumEventType mEventType;
	public int mTime;
	Location mLocation;

	public Event(EnumEventType type, int time) {
		mEventType = type;
		mTime = time;
	}

	public Event(EnumEventType type, int time, Location location) {
		mEventType = type;
		mTime = time;
		mLocation = location;
	}

	public Event(Event event, int timeDelay) {
		mEventType = event.mEventType;
		mTime = event.mTime + timeDelay;
		mLocation = event.mLocation;
	}

//Comparing to sort events by time
	@Override
	public int compareTo(Event event) {
		// http://docs.oracle.com/javase/1.4.2/docs/api/java/lang/Comparable.html
		if (mTime < event.mTime) {
			return -1;
		}
		if (mTime == event.mTime) {
			return 0;
		}
		return 1;
	}
```

### #EventParty

```
public class EventParty extends Event{
	public EventParty(EnumEventType type, int time, Location location, Person host, List<Person> pplInvited) {
		super(type, time, location);
		mAttendees = new HashMap<Person, Boolean>();
		mHost = host;
		for (Person iPerson : pplInvited){
			mAttendees.put(iPerson, false);
		}
	}

	public EventParty(EventParty party, EnumEventType type, int timeDelay, List<Person> pplInvited){
		super(type, party.mTime + timeDelay, party.mLocation);
		mAttendees = new HashMap<Person, Boolean>();
		mHost = party.mHost;
		for (Person iPerson : pplInvited){
			mAttendees.put(iPerson, false);
		}
	}

	public EventParty(EventParty party, int timeDelay){
		super(party.mEventType, party.mTime + timeDelay, party.mLocation);
		mHost = party.mHost;
		mAttendees = party.mAttendees;
	}

	public Person mHost;
	public Map<Person, Boolean> mAttendees; //1 is attending, 0 unknown (remove if not coming)
```
