The following page contains CRC cards for the app.

## Event Classes

### Event
| Responsibilities | Collaborators |
|------------------|---------------|
|Stores the info for the event |Organizer|
|Stores all users that have at some point registered to this event|RegistrationList|
|Sends notification to users whose status were changed|Notification<br>User|
|Can store a QR code than redirects to a given event |CameraFragment|
|Can take the users geolocation data and only allows them to enter if within a certain range of the event |User|

### RegistrationList
| Responsibilities | Collaborators |
|------------------|---------------|
|Stores the event that this object is associated with|Event|
|Lists consist of attending, selected, invited, waiting, cancelled, declined, and removed users |User<br>EventDb|
|Randomly selects users from the waiting list of this event|Event<br>User<br>EventDb<br>SelectedUser|

### Tag
| Responsibilities | Collaborators |
|------------------|---------------|
|Can be applied to filter people to events|Event<br>User<br>EventFragment<br>EventListAFragment|
|Tags that denote the type of event/themes||

### EventArrayAdapter
| Responsibilities | Collaborators |
|------------------|---------------|
|Adapts Event objects into listView items from array |Event|

## Notifications
### Notification
| Responsibilities | Collaborators |
|------------------|---------------|
|Stores the Event that was responsible for sending the notification|Event|
|Stores the Organizer who sent the notification (if any)|Organizer|
|Stores the event the notification is associated with|Event|
|Sends notifications to push notifications|FirebaseMessagingService|
|Stores and displays the message||
|Stores the date of when the message was sent||

### NotificationArrayAdapter
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays listView of notifications|Notification|

## User Types
### User
| Responsibilities | Collaborators |
|------------------|---------------|
|View events|Event|
|Sign up for events|Event|
|Receive notifications about events signed up for/watching|EventFragment|
|Can view history of events attended/signed up for|EventFragment|
|Can view history of notifications received|NotificationFragment|
|Automatically record the event the user signed up for|Event|
|Automatically record the notification the user received|NotificationDb|
|Manages tags|Tag|
|Manages user info|ProfileFragment|
|Can scan QR codes to sign up|CameraFragment|
|Stores the users geolocation data||

### Organizer
| Responsibilities | Collaborators |
|------------------|---------------|
|Create a new Event|Event<br>EventDb|
|Modify an existing Event (such as event information) created by the Organizer|Event|
|Delete an Event created by the Organizer|Event<br>EventDb|
|View Events created by the Organizer|EventArrayAdapter|
|Remove entrants|User<br>Event|
|Can assign Co-organizers|User<br>Event<br>ManageCoOrganizerFragment|
|Send notifications to selected entrants|User<br>|
|Send notifications to waiting entrants|User<br>|
|Send notifications to cancelled entrants|User<br>|

### Admin
| Responsibilities | Collaborators |
|------------------|---------------|
|Delete an event|Event<br>EventDb|
|Delete an image from an event|Event|
|Delete a profile|User<br>UserDb|
|Remove organizers|Organizer<br>UserDb|
|View notifications sent by organizers|NotificationArrayAdapter|

### UserAdapter
| Responsibilities | Collaborators |
|------------------|---------------|
|Listview of Array of users|User<br>SignedFragment<br>OrganizerListAFragment<br>ProfileListAFragment|

## Comments
### Comment
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows users to make a comment|CommentDb|
|Stores the User's device ID that made this comment|User|
|Stores the Event's ID that the comment is on|Event|
|Stores the comment itself as well as its timestamp||

## Firestore Classes

### UserDb
| Responsibilities | Collaborators |
|------------------|---------------|
|Adds new users into database, specifies their level of access, IE entrant, admin, or organizer |MainActivity<br>User|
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

### NotificationDb
| Responsibilities |Collaborators|
|------------------|--------------|
|Adds a new notification into the database|Notification|
|Read values from database||
|Delete from database||

### NotificationDbConnector
| Responsibilities | Collaborators |
|------------------|---------------|
|Connects to the firebase database|NotificationDb|

### NotificationSender
| Responsibilities | Collaborators |
|------------------|---------------|
|Sends the notifications to users via Firebase Cloud|NotificationDb, UserDb|

### FirebaseNotifcationHandler
| Responsibilities | Collaborators |
|------------------|---------------|
|Notify the user that a notification was received|User|
|Save the notification to the database|NotificationDb|

### CommentDB
| Responsibilities | Collaborators |
|------------------|---------------|
|Adds new comments into the database|Comment|

## User UI Fragments

### MainActivity
| Responsibilities | Collaborators |
|------------------|---------------|
|Once signed in, sends users to EventFragment|EventFragment|

### LoginFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows users of all types to sign in|User<br>Admin<br>Organizer|
|Allows new users to sign up|User<br>UserDb|

### InfoUEventFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays the info of an event|Event|
|User can join waiting list|Event|
|User can leave waiting list|Event|
|User can accept/reject offer|Event|
|User can report Event|Event<br>Admin|

### CameraFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows users to open their camera to scan qr codes that allow them to view event info|User<br>Event|
|Button to return to previous screen||

### NotificationFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays notifications from tracked/applied for events|User<br>Organizer<br>Event<br>NotificationArrayAdapter|
|Displays notifications from the system|Admin<br>NotificationArrayAdapter|
|Pulls information from database|NotificationDb|
|Bar on bottom to navigate to other screens||

### ProfileFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays User info|User|
|Manage User info|User|
|Sets Tags|Tag|
|Delete Profile|UserDb|
|Contains an admin toggle which for select users, changes the bar on the bottom to contain admin features|Admin|
|Button to return to previous screen||

### EventFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|First screen on login|MainActivity|
|Lists the available events|Event<br>EventArrayAdapter|
|Users can sort events by tag|Tag|
|Users have option to change list to their attended event History|User<br>EventArrayAdapter<br>|
|If you are a organizer, you can sort by your created events|Organizer|
|Bar on bottom to navigate to other screens||

### LotteryInfoFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a popup that shows the information on how user selection works in an event|Event|

### ReportFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows users to report an event|User<br>Event|

### EventListAFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of events|EventArrayAdapter|
|Allows the admin to moderate|Event|
|Bar on bottom to access other admin fragments and profile||

### OrganizerListAFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of organizers|UserArrayAdapter|
|Allows the admin to moderate|Organizer|
|Bar on bottom to access other admin fragments and profile||

### ProfileListAFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of all users|UserArrayAdapter|
|Allows the admin to moderate|User|
|Bar on bottom to access other admin fragments and profile||

### ImageListAFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of event images|EventArrayAdapter|
|Allows the admin to moderate|Event|
|Bar on bottom to access other admin fragments and profile||

## Organizer UI Fragments
### EventCreationFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|Allows an organizer to create an event|Event|

### InfoOEventFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
|View the information of an organizer's created events|Event|
|Edit the information of an event|Event|
|Allows the organizer to send notifications to users associated with the event|Notification<br>user|
|Allows the organizer to open up applicant info|SignedFragment|
|Allows organizers to draw participants|Event|
|Allows organizers to make QR codes|Event|

### SignedFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of users who have signed up for the event|UserArrayAdapter<br>Event|
|Organizer can sort by cancelled, waiting, and selected participants|UserArrayAdapter<br>Event|
|A button to open a map of Entrants|MapFragment|
|Button to export attendees as a csv|Event|

### MapFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|A map of entrants for a given event|User <br>Event|
|A button to go back to the previous screen|SignedFragment|

### OrganizerUserListFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays the list of all entrants with any status in an event|Event<br>RegistrationList<br>UserArrayAdapter|
|Organizer can cancel entrants with a popup window to confirm it|UserDb<br>RemoveUserPopUpDialog|
|Organizer can filter users by status by showing a popup window|FilterUserPopUpDialog|
|Organizer can view a heat map of users that signed up in their event||

### SendNotificationDialog
| Responsibilities | Collaborators |
|------------------|---------------|
|Stores the event that is sending or is associated with the notification|Event|
|Sends notifications to users in the registration list|RegistrationList<br>NotificationSender|

### PermenantWarningFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|||

### FilterUserPopUpDialog
| Responsibilities | Collaborators |
|------------------|---------------|
|Filters entrants that were registered in the event by status|RegistrationList<br>OrganizerUserListFragment|

### RemoveUserPopUpDialog
| Responsibilities | Collaborators |
|------------------|---------------|
|Cancels entrants that were registered in the event|RegistrationList<br>OrganizerUserListFragment|

## Admin UI Fragments

### AdminCommentFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of comments made by users for the Admin|CommentDb|
|Allows Admin to delete comments|CommentDb|

### AdminImageFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of Images in events for the Admin|EventDb|
|Allows Admin to delete Images in the event|EventDb|

### AdminNotificationFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of notifications sent to users by event or organizers for the Admin|NotificationDB|

### AdminOrganizerFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of organizers for the Admin|UserDb<br>UserAdapter|
|Allows Admin to remove organizers|UserDb|

### AdminProfileFragment
| Responsibilities | Collaborators |
|------------------|---------------|
|Displays a list of all profiles for the Admin|UserDb<br>UserAdapter|
|Allows Admin to remove profiles|UserDb|
|Can filter by organizers|AdminOrganizerFragment|