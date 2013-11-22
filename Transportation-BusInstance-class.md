```
class BusInstance {
    int BusNumber;
    int CurrentStop;
    ArrayList<Rider> Riders;
    enum State { readyToTravel, traveling, readyToUnload, unloading, readyToBoard, boarding }
    State state;

    boolean isBusy() {
        return state == traveling || state == unloading || state == boarding;
    }
}
```