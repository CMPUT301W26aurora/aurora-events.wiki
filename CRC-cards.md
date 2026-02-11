The following page contains CRC cards for the app.

## Event Classes

### Event
| Responsibilities | Collaborators |
|------------------|---------------|
|- Stores the info for the event <br>- Contains a list of potential participants<br>- contains a list of the accepted/potential participants after selection|User<br>EventArrayAdapter<br>Organizer<br>CreateEventOFragment<br>EditEventOFragment<br>CreatedEventFragment<br>EventFragment|
### EventArrayAdapter
| Responsibilities | Collaborators |
|------------------|---------------|
|-Adapts Event objects into listView items from array |Event<br>EventFragment<br>EventListAFragment<br>HistoryFragment<br>CreatedEventFragment|