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
### Tag
| Responsibilities | Collaborators |
|------------------|---------------|
|- Tags that denote the type of event/themes<br>- Can be applied to filter people to events<br>|Event<br>User<br>EventFragment<br>EventListAFragment|

### EventFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|- Displays events to user<br>- User can click on events to expand info<br>- Allows users to sign up for events|User<br>Event<br>EventArrayAdapter|

## User Types
### User
| Responsibilities | Collaborators |
|------------------|---------------|
|- base class for users<br>- View events <br>- Sign up for events<br>- Recives push notifications about events signed up for/watching<br>-Can view history of events attended/signed up for<br>- Manages tags<br>- manages user info<br>- Can scan QR codes to sign up|Event<br>LoginFragment<br>EventFragment<br>NotificationsFragment<br>Tag<br>ProfileFragment<br>CameraFragment|
