


***

<h3>Administrator<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Can browse/remove events <br> Can browse/remove images <br> Can browse/remove profiles   | App | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Administrator calls on the App Class to handle the logic needed to remove items. 	|


***

<h3>Attendee<h3>


| Responsibilities | Collaborators |
| ----- | ---- |
| Can check into events.  <br> Able to Modify and upload profile information, which is listed on bottom of the CRC card. <br> Receives push notifications on the app given by event organisers. <br> View event details and announcements. <br> Should not be required to login.   | App | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Profile Information Includes<br>- Profile picture<br>- Name<br>- Homepage<br>- Contact Information.<br>If empty, profile picture should be automatically generated based on name.	


***
<h3>Organiser<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Can create a new event. <br> Generate/reuse a unique QR code. <br> Generate a unique promotion QR code. <br> View the list of checked-in attendees.  <br> Track real-time attendance. <br> Send notifications to all attendees through the app. <br> Upload an event poster. <br> Receive alerts for important milestones. <br> Share QR code image to other apps. <br> See on a map where users are <br> checking in from.   | App | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| The List of Attendees must also include information about how many times an attendee has checked into an event. 	|

***

<h3><<Abstract>> User<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Have a userID <br> Have a password <br> Have a name   | Organizers <br> Attendee <br> Administrator | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Organisers, Attendee, Administrator inherit from User 	|


***
<h3>App<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| The App class is our controller that modifies our application state. <br> Handles deletion events if an Administrator want's to delete any items.   | FireBase | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Handles the logic  for Administrator's deletion events. Interacts with the firebase backend to delete items. 	|


***
<h3>Events<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Have a QRcode <br> Have an event organiser <br> Have location   | App | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Each Event shares similar attributes, as each Event has a QR-Code, Organiser, Location, etc. Therefore we make it a class.. 	|


***
<h3>FireBase<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Keeps track of Profile Information <br> Keeps track of Event information <br> Keeps track of Images <br> Stores notification messages <br> Stores Attendee Lists for events   | App <br> Events <br> Organizer <br> Attendee <br> Administrator | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Administrator calls on the App Class to handle the logic needed to remove items. 	|


***
<h3>QR-Scanner<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Scans QR-Codes <br> Generate unique QR-Codes <br> Links Event to QR-Code   | App | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Imported Class, or we extend an imported class for specialization. 	|

***

