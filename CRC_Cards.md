
***

<h3>User<h3>


| Responsibilities | Collaborators |
| ----- | ---- |
| Can check into events.  <br> Able to Modify and upload profile information, which is listed on bottom of the CRC card. <br> Receives push notifications on the app given by event organisers. <br> View event details and announcements. <br> Should not be required to login. <br> Can create a new event. <br>  Can create a new event. <br> View the list of checked-in attendees. <br> Track real-time attendance. <br> Send notifications to all attendees through the app. <br> Upload an event poster. <br> Receive alerts for important milestones. <br> Create/Share QR code image to other apps. <br>See on a map where users are checking in from.|FirebaseUserController, Event, Image, Profile, Announcement | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
 	


***

<h3> << Abstract >> Profile<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Have a User's name <br> Have a User's email <br> Have a Profile Image <br> Autogenerate Profile photo based on User's name   | User | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| User has a composition relation with Profile 	|


***

<h3>Image<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Have an Image Url linking it to firestorage <br> Has an image source  | Profile, Event, QRScanner, FirebaseQRController | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| In firestore, an Image is stored as a url	|

***

<h3>Announcement<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Have a EventID it's associated to <br> Have an announcement message <br> Has an Event name to display | FirebaseAnnouncementController, Event | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Each announcement belongs to exactly one event	|

***

<h3>Events<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Have a check-in and promotional QRcode <br> Have an event organiser <br> Has a list of Signup/CheckIn users <br> Has geolocation toggle <br> | App, QRScanner, FirebaseEventController | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Each Event shares similar attributes, as each Event has a QR-Code, Organiser, Location, etc. Therefore we make it a class.. 	|




***
<h3>FirebaseAttendanceController<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Keeps track of attendance for an Event. <br> Updates firestore when a user signs-up/checks-in to an Event <br> Pulls Attendee Lists for events   | App <br> Events <br> User | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
|  	|


***
<h3> QRScanner <h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Scans QR-Codes <br> Generate unique QR-Codes <br> Links Event to QR-Code   | FirebaseQrCodeController, MainActivity | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Design Pattern: Adapter for the imported the google code scanner for android|

***
<h3> FirebaseQrCodeController <h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Handles Check-in from QR-Scanning <br> Handles deleting QR-codes <br> Handles creation/reusing of QR-codes   | QRScanner, MainActivity | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Design Pattern: Adapter for the imported the google code scanner for android|

***

<h3> FirebaseUserController<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Handles automatic sign in <br> Pulls current user ID <br> Adds/Deletes user in Firestore <br> Gets a list of all users  | All controllers, MainActivity, Firestore | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
|  	|

***

<h3> FirebaseAnnouncementController<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Handles adding an Announcement to firestore <br> Pulls all announcements pertaining to a user <br> Setups an announcement listener for push notifications  | User, MainActivity, Announcement | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
|  	|


***

<h3> SettingsDataSingleton<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Stores all of the user's App Settings <br> Stores the geolocation of the user, given the user allows geolocation <br>  | User, Event, MainActivity | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
|  Uses the Singleton Design Pattern	|

***
