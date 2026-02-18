The following page contains CRC cards for the app.

## Event Classes

### Event
| Responsibilities | Collaborators |
|------------------|---------------|
|Stores the info for the event|Organizer|
|Contains a lists of potential participants|User|
|Lists consist of selected, waiting, and cancelled users|User|

### EventArrayAdapter
| Responsibilities | Collaborators |
|------------------|---------------|
|Adapts Event objects into listView items from array |Event|

### Tag
| Responsibilities | Collaborators |
|------------------|---------------|
|Tags that denote the type of event/themes||
|Can be applied to filter people to events|Event<br>User<br>EventFragment<br>EventListAFragment|

### EventFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays events to user|User|
|User can click on events to expand info|Event<br>InfoUEventFragment|
|Allows users to sign up for events|EventArrayAdapter|
|Can Sort by tags and time|Event|

### InfoUEventFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays the info of an event|Event|
|User can join waiting list|Event|
|User can leave waiting list|Event|
|User can accept/reject offer|Event|
|User can report Event|Event<br>Admin|

### EventHistoryArrayAdapter
| Responsibilities | Collaborators |
|------------------|---------------|
|Stores the user who is associated with the history|User|
|Store the events and the dates the user has signed up for|Event|

## Notifications
### Notification
| Responsibilities | Collaborators |
|------------------|---------------|
|Stores and displays the message||
|Stores the Organizer who sent the notification (if any)|Organizer|
|Stores the date of when the message was sent||
|Stores which event the notification is associated with|Event|

### NotificationArrayAdapter
| Responsibilities | Collaborators |
|------------------|---------------|
|Stores the user who is associated with the history|User|
|Displays listView of notifications|Notification|

## User Types
### User
| Responsibilities | Collaborators |
|------------------|---------------|
|Base class for users||
|View events|Event|
|Sign up for events|Event|
|Receive notifications about events signed up for/watching|EventFragment|
|Can view history of events attended/signed up for|EventHistoryFragment|
|Can view history of notifications received|NotificationFragment|
|Automatically record the event the user signed up for|EventHistoryArrayAdapter|
|Automatically record the notification the user received|NotificationArrayAdapter|
|Manages tags|Tag|
|Manages user info|ProfileFragment|
|Can scan QR codes to sign up|CameraFragment|

### Organizer
| Responsibilities | Collaborators |
|------------------|---------------|
|Create a new Event|EventArrayAdapter|
|Modify an existing Event (such as event information) created by the Organizer|Event|
|Delete an Event created by the Organizer|EventArrayAdapter|
|View Events created by the Organizer|EventArrayAdapter|
|Cancel entrants|User<br>Event|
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
|Listview of Array of users|User<br>UserSignedFragment<br>CancelledFragment<br>AttendingFragment|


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
|Adds new events into database, stores info of the event and participants|Event|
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


## User UI Fragments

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

### EventHistoryFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays of the event the user has previously signed up for|User<br>EventHistoryArrayAdapter|
|Can filter with tags|Tag|

### ProfileFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays User info|User|
|Manage User info|User|
|Sets Tags|Tag|
|Delete Profile|UserDb|

### MainFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|The home screen for the user||
|Button to open camera to scan QR codes|CameraFragment|
|Button to open the notification screen|NotificationFragment|
|button to open the history of events viewed|EventHistoryFragment|
|Button to open the profile of a user|ProfileFragment|
|Button to open the list of available events|EventFragment|
## Admin Classes

### AdminFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows an admin user to use their additional functionality||
|Button to open a list of events|EventListAFragment|
|Button to open a list of users|ProfileListAFragment|
|Button to open a list of organizers|OrganizerListAFragment|
|Button to open a list of Images|ImageListAFragment|

### EventListAFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of events|EventArrayAdapter|
|Allows the admin to moderate|Event|

### OrganizerListAFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of organizers|UserArrayAdapter|
|Allows the admin to moderate|Organizer|

### ProfileListAFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of all users|UserArrayAdapter|
|Allows the admin to moderate|User|

### ImageListAFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of event images|EventArrayAdapter|
|Allows the admin to moderate|Event|

## Organizer classes

### CreateEventFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows an organizer to create an event|Event|

### CreatedEventFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows an organizer to view their created events|Organizer<br>EventArrayAdapter|
|Organizer can open an event to view its info|InfoOEventFragment|

### InfoOEventFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|View the information of an organizer's created events|Event|
|Edit the information of an event|Event|
|Allows the organizer to send notifications to users associated with the event|Notification<br>user|
|Allows the organizer to open up applicant info|SignedFragment|

### SignedFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of users who have signed up for the event|UserArrayAdapter<br>Event|
|Organizer can sort by cancelled, waiting, and selected participants|UserArrayAdapter<br>Event|


