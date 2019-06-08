- TransportationBus bus
- TransportationRider r

| \#  | Sender  | Message                                          | Description                                          |
| --- | ------- | ------------------------------------------------ | ---------------------------------------------------- |
| 1   | **r**   | **bus**.msgNeedARide(this, int riderCurrentStop) | Rider arrived at bus stop; notifies bus              |
| 2   | **bus** | **r**.msgBoardBus()                              | Bus arrived at rider's stop; instruct rider to board |
| 3   | **r**   | **bus**.msgImOn(this)                            | Rider instruct bus to add rider to riders list       |
| 4   | **bus** | **r**.msgAtStop(int busCurrentStop)              | Bus at a stop; notify all riders which stop          |
| 5   | **r**   | **bus**.msgImOff(this)                           | Rider instructs bus to remove rider from riders list |
