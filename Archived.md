# Archived Files

***
## Project Part 3 UML:
<img width="1071" alt="Screenshot 2024-03-07 at 12 02 11 AM" src="https://github.com/CMPUT301W24T07/Quick-scanneR/assets/90734935/4ee0a269-c9a5-4db7-9212-89ba5a71fc19">

***

# Project Part 3: UI Mockups and Storyboards

***

## UI Mock-ups
![image](https://github.com/CMPUT301W24T07/Quick-scanneR/assets/90734935/3839f064-abde-430e-8082-998a69d2b84f)
![image](https://github.com/CMPUT301W24T07/Quick-scanneR/assets/90734935/8b6b3964-bffe-4796-adc1-d5be3d2a8e6d)


***

## Storyboard Overview: (Part 1 of 6)
How our stories are connected.
![checkpoint](https://github.com/CMPUT301W24T07/Quick-scanneR/assets/90734935/31c2787f-47dd-49d5-8d24-56d7b47ae804)

***

## Storyboards (Part 2 of 6)
### Announcements
![image](https://github.com/CMPUT301W24T07/Quick-scanneR/assets/90734935/50e06152-6c73-48cb-84a6-4c458e277d70)

***

## Storyboards (Part 3 of 6)
### Admin
![image](https://github.com/CMPUT301W24T07/Quick-scanneR/assets/90734935/7b7454d6-c091-41b0-bd19-bd1229bd2cb8)

***

## Storyboards (Part 4 of 6)
### Profile 
![image](https://github.com/CMPUT301W24T07/Quick-scanneR/assets/90734935/af1990ce-6c34-411d-aae1-aa8bbe478908)

***
## Storyboards (Part 5 of 6)
### Events details/sharing/notifications
![image](https://github.com/CMPUT301W24T07/Quick-scanneR/assets/90734935/0ce2dc23-f605-44ce-b995-e14345605300)


***

## Storyboards (Part 6 of 6)
### QR-Scanner and Events Page
![image](https://github.com/CMPUT301W24T07/Quick-scanneR/assets/90734935/371d1b2b-bbd0-4576-a048-f886cecb1921)


***

### Project Part 2: Figma UI Planning (Archived)
![](https://github.com/CMPUT301W24T07/Quick-scanneR/blob/main/doc/UI.png)

Last Updated: April 7th 2024




***

<h3>User<h3>


| Responsibilities | Collaborators |
| ----- | ---- |
| Can check into events.  <br> Able to Modify and upload profile information, which is listed on bottom of the CRC card. <br> Receives push notifications on the app given by event organisers. <br> View event details and announcements. <br> Should not be required to login. <br> Can create a new event. <br>  |FirebaseUserController, Event, Image, Profile, Announcement | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| 	


***

<h3> << Abstract >> Profile<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Have a user's name <br> Have an email <br> Have an Image   | User | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| User has a Profile 	|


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
<h3><<Controller>> QRScanner<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Scans QR-Codes <br> Generate unique QR-Codes <br> Links Event to QR-Code   | App, MainActivity | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Imported the google code scanner for android, 	|

***

<h3> FirebaseUserController<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Handles automatic sign in <br> Pulls current user ID <br> Adds/Deletes user in Firestore <br> Gets a list of all users  | App, All controllers, MainActivity, Firestore | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
|  	|

***

<h3>Admin<h3>

| Responsibilities | Collaborators |
| ----- | ---- |
| Can browse/remove events <br> Can browse/remove images <br> Can browse/remove profiles   | App | 

| Description (Back of Card)                                                       	|
|----------------------------------------------------------------------------------	|
| Administrator calls on the FirebaseController classes to handle the logic needed to remove items. 	|

