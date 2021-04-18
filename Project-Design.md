## USE CASE

![use case UML](https://github.com/yanngan/YANA/blob/master/use-case.png)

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


## USE CASE Templates
Name : Withdraw Cash
Brief Description – Withdraw cash from an approved account using an ATM machine 
Actor : Client, Bank
Pre-conditions :  User already logged-in ;  A menu is active with ‘withdraw’ option
Basic Flow:
	(1) Client initiates this use case by selecting ‘withdraw’
	(2) System get all the accounts (use case get Account)
	(3) System displays all the accounts and prompts to select any one
	(3) Client selects one account
    (4) System prompts for the amount
	(5) Client indicate an amount
	(6) System issues money, update record, and confirms
Alternative flow:
   (3) & (4) System selects the only one available account
Exception  Flow- (6) requested amount is bigger than balance, system display message 
Post-conditions : Amount is deducted from user’s account
