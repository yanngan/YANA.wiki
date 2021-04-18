## USE CASE

![use case UML](https://github.com/yanngan/YANA/blob/master/use-case.png)

## USE CASE Templates
* **Name:** <u>Sign in</u>
* **Brief Description:** Restrict the access of the users to our systems / application
* **Actor:** User / Admin
* **Pre-conditions:**  User already signed in, User must have a legit Facebook account
* **Basic Flow:**


	   (1) User open the application
 	   (2) If the user is not a first-time user - automatically logged in the app using local database
 	   (3) IF the user is a first-time user
		   (3.1) authenticate with Facebook
 		   (3.2) User unique ID is returned
 		   (3.3) check if the user exists in our database
 		   (3.4) if yes log in if not go to User Registration
 	   (4) User is logged in!
* **Alternative flow:** none
* **Exception Flow:** (3.1) Facebook API not working 
* **Post-conditions:** User is logged in the application

***

* **Name:** <u>Open Activity</u>
* **Brief Description:** User opt to create an activity in the application
* **Actor:** User
* **Pre-conditions:**  User already logged in; user is not banned from creating activities.
* **Basic Flow:**

	   (1) User open the application and signing in
	   (2) User go to the locations page (map / list)
	   (3) User opt to the creating event option
		   (3.1) User fills in all the event requirements
		   (3.2) requirements are getting checked by the application according to a specific criterion
	   (4) Event is published!
* **Alternative flow:** none
* **Exception Flow:** (3.2) User Must have a maximum of 1 event active in the same time.
* **Post-conditions:** none

***

* **Name:** <u>Join Activity</u>
* **Brief Description:** User opt to join an activity in the application
* **Actor:** User
* **Pre-conditions:**  User already logged in; user is not banned from joining activities.
* **Basic Flow:**

	   (1) User open the application and signing in
	   (2) User go to the locations page (map / list)
	   (3) User is browsing all the events
	   (4) User press on a desired event
		   (4.1) User read all the event specifications
		   (4.2) User opt in the joining this event
		   (4.3) Event creator receives a join request notification
		   	   (4.3.1) Event creator decides: Approve, Decline Request, or chat with the request sender
	   (5) Join request is approved / Denied.
* **Alternative flow:** none
* **Exception Flow:** (4) User is banned from joining events, (4.1) User age is lower than the allowed age in that place.
* **Post-conditions:** none

***

* **Name:** <u>Chat between users</u>
* **Brief Description:** Chat that the users can use over each event.
* **Actor:** User
* **Pre-conditions:**  User already logged in; user created an even / asked to join an event, user is not banned from using chat.
* **Basic Flow:**

	   (1) User open the application and signing in
	   (2) User create an event / request to join an event
	   (3) Event creator decided to use chat
	   (4) System opens a chat for both users to use
	   (5) Users are talking to each other about the event!
* **Alternative flow:** none
* **Exception Flow:** (4) User is banned from using chat.
* **Post-conditions:** none                            

***

* **Name:** <u>Manage Board Events</u>
* **Brief Description:** Manage all the events and notifications of the bulletin board.
* **Actor:** Admin
* **Pre-conditions:**  Admin logged into Firebase console.
* **Basic Flow:**

	   (1) Admin go to Board Event Collection in Firebase FireStore.
		   (1.1) Admin create a new event document
			   (1.1.1) Admin fills in all the required fields
		   (1.2) Admin deleted an event document
		   (1.3) Admin edit an already existing event field’s
	   (5) Event is Created / Deleted / Edited!
* **Alternative flow:** none
* **Exception Flow:** none
* **Post-conditions:** Event must meet the following requirements.


## Requirements
### Functional Requirements

* sign in with Facebook API
* run on android (minimum API 23/24)
* run on iOS (minimum iOS 7/8)
* user interface
* admin interface (control and management)
* user can open activity
* user can join activity
* user can see all open activity on list
* user can see all open activity on map
* user can have chat with user that have open activity
* user can see event board
* admin can add event to board


### Non-Functional Requirements

* app open in 3 sec
* easy to sign in (max 10 step)
* easy to log in (keep the login open, in case of log out use facebook log-in max 4 step)
* use firebase  for DB
* use firebase for admin action


### Risk Assessment ( Main Risk )
![Risk Assessment](https://github.com/yanngan/YANA/blob/master/Risk%20Assessment.png)


