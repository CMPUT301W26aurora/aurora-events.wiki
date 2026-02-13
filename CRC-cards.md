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
|-Adapts Event objects into listView items from array |Event<br>EventFragment<br>EventListAFragment<br>HistoryFragment<br>CreatedEventFragment|
### Tag
| Responsibilities | Collaborators |
|------------------|---------------|
|- Tags that denote the type of event/themes<br>- Can be applied to filter people to events<br>|Event<br>User<br>EventFragment<br>EventListAFragment|

### EventFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays events to user|User|
|User can click on events to expand info|Event|
|Allows users to sign up for events|EventArrayAdapter|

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
