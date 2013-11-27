


###Classes

####Event
```
	public enum EnumEventType {GET_CAR, JOB, EAT, DEPOSIT_CHECK, ASK_FOR_RENT, MAINTAIN_HOUSE, INVITE1, INVITE2, RSVP1, RSVP2, PARTY, BOARD_BUS, EXIT_BUS};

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

####public class EventParty extends Event{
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