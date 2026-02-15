The following page contains CRC cards for the app.

## Event Classes

### Event
| Responsibilities | Collaborators |
|------------------|---------------|
|Stores the info for the event|Organizer|
|Contains a list of potential participants|User|
|Contains a list of the accepted/potential participants after selection|User|

### EventArrayAdapter
| Responsibilities | Collaborators |
|------------------|---------------|
|Adapts Event objects into listView items from array |Event<br>EventFragment<br>EventListAFragment<br>HistoryFragment<br>CreatedEventFragment|
### Tag
| Responsibilities | Collaborators |
|------------------|---------------|
|Tags that denote the type of event/themes||
|Can be applied to filter people to events|Event<br>User<br>EventFragment<br>EventListAFragment|

### EventFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays events to user|User|
|User can click on events to expand info|Event|
|Allows users to sign up for events|EventArrayAdapter|
|Can Sort by tags and time|Event|

## User Types
### User
| Responsibilities | Collaborators |
|------------------|---------------|
|Base class for users||
|View events|Event|
|Sign up for events|LoginFragment|
|Recives push notifications about events signed up for/watching|EventFragment|
|Can view history of events attended/signed up for|NotificationsFragment|
|Manages tags|Tag|
|Manages user info|ProfileFragment|
|Can scan QR codes to sign up|CameraFragment|

### Organizer
| Responsibilities | Collaborators |
|------------------|---------------|
|Create a new Event|Event<br>EventArrayAdapter|
|Modify an existing Event (such as event information) created by the Organizer|Event|
|Delete an Event created by the Organizer|EventArrayAdapter|
|Can cancel entrants|User<br>Event|
|Send notifications to selected entrants|User|
|Send notifications to waiting entrants|User|
|Send notifications to cancelled entrants|User|


### Admin
| Responsibilities | Collaborators |
|------------------|---------------|
|Delete an event|EventArrayAdapter|
|Delete an image from an event|Event|
|Delete a profile|UserArrayAdapter|
|Remove organizers|Organizer|
|View notifications sent by organizers|NotificationArrayAdapter|

### UserArrayAdapter
| Responsibilities | Collaborators |
|------------------|---------------|
|Takes users and adapts into listview items from Array|User<br>ProfileListAFragment<br>UserSignedFragment<br>CancelledFragment<br>AttendingFragment|


## Firestore Classes

### UserDb
| Responsibilities | Collaborators |
|------------------|---------------|
|Adds new users into database, specifies their level of access, IE entrant, admin, or organizer |loginFragment<br>User|
|Updates values of users in the database|User|
|Reads values in data base||
|Deletes users from database||

### EventDb
| Responsibilities | Collaborators |
|------------------|---------------|
|Adds new events into database, stores info of the event and particpants|Event|
|Updates values of events|Event<br>Organizer|
|Reads values in data base||
|Deletes Events from database||

### UserDbConnector
| Responsibilities | Collaborators |
|------------------|---------------|
|Connects to the firebase database|UserDb|


### EventDbConnector
| Responsibilities | Collaborators |
|------------------|---------------|
|Connects to the firebase database|EventDb|

## User Ui Fragments

### LoginFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows users of all types to sign in|User<br>Admin<br>Organizer|
|Allows new users to sign up|User<br>UserDb|

### CameraFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows users to open their camera to scan qr codes that allow them to view event info|User<br>Event|

### NotificationFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays notifications from tracked/applied for events|User<br>Organizer<br>Event<br>NotificationArrayAdapter|
|Displays notifications from the system|Admin<br>NotificationArrayAdapter|

### HistoryFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Takes information of attended events by the user and displays them|User<br>EventArrayAdapter|
|Can filter with tags|Tag|

### ProfileFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays User info|User|
|Manage User info|User|
|Sets Tags|Tag|
|Delete Profile|UserDb|






