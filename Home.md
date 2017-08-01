Welcome to the ChoreMates-iOS wiki!


## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
[explain the goal of the app]
Organize chores by having them done by a roomate on an agreed date.

#### Audience
[who is this app targeting?]
Anyone with roomates, family/ who is in fraternity/sorority

#### Experience
[how will your users interact with this app?]
Create a group, inviting each other with e-mail.
Designate a chore to a person, add the chore name/title and date it is due. 
Check it if it's complete, otherwise, it will have a ? on the checkmark.

You can see who is doing their chores looking at their scores (good if +,
bad if they are in the -).

[Back to top ^](#)

---

### Technical

#### Screens
* [list the different screens used in the app]

#### External services
* [list which APIs or external services will your app use?]

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]
Log In, Chores, Weekly Calendar, Housemates, Account Setting
* View Controllers
  * [list all view controllers you will need]
LoginViewController, WeeklyCalendarViewController, AddChoreViewController, ChoresViewController, HousematesViewController, AccountSettingViewController
* Other Classes
  * [list any other classes you will need]
Users.swift, chores.swift, calendar.swift,

#### Data models
* [list all Firebase data models your app will need]

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* [goals for the week]
Have the log in viewController set up with Firebase, in order to keep data of the logged in e-mail.
Finish the interface - have all of viewControllers on main.storyboard ready, focus on ChoresViewController first

Which one do I work on first? The core functionality - Calendar, adding chore
OR
Having the Log in working first, with Firebase?


#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]
How to keep a group of housemates by e-mail referrals.

Done - I was able to use Firebase for log in, sign up, and resetting passwords.
However, I haven't gotten to the ChoresViewController yet. I'll need to finish the UI on the storyboard and link all of the buttons, and figure out how to store the data and sync it on Firebase

- I was able to embed a Navigation controller in front of the log in view controller in order to delete
excess NV Controllers in front of all the tab bars.

- Have a single viewController to Add and Edit a chore.
- Parts of the ^ = Have a textField for the chore title, assignment: a person, next Due: today/ Thur Jul 20, 


####Week 2

Wednesday

- [x] how would i structure Firebase? [An hour, look at Makestagram]

Thursday
AllChoresViewController 

- [x] Need Service struct for every type of object [Check out Makestagram's Struct class]
- [x] hard coded/dummy data in the tableView . [Several hours]

Friday

- [x] detail view controller - laid in storyboard
- [x] detail VC - connect outlets and actions [a few minutes]
- [x] detail VC - follow/real through tutorial on picker view [30m - 1h]
- [x] detail VC - implement own picker view [2h]
- [x] detail VC - write logic for day button actions [1 - 2h]

####Week 3

Monday

- [x] detail VC - set up unwind segue in storyboard (refer to make notes tutorial) [30m]
- [x] detail VC - implementing segue (save chore and pass back to previous VC in prepare(forSegue:)) [1h]
- [x] all chores VC - first section is my chores. [An hour]
- [x] all chores VC - Second one includes chores of other housemates [1h]
two arrays, one is the user's chore array, the second is other's array.
[To think of how to do data structure for this... o m g
Would I use if/else statements to check of the Assignment will be my name, if so, ]
   
******* FINISHED LOCAL MVP *********

Tuesday

- [x] finished up local mvp

Wednesday

- [x] implement login with groups [4h]
- [x] storyboard + outlets [1h]

Thursday

- [x] refactoring existing user signup [2-3h]
- [x] integrating the UserService.show fxn []
- [x] group S - implement addUser(toGroup:) [2h]


Friday

- [x] group S - figure out how to implement group creation/joining (ask instructor to help if needed) [1h]
                ^ I input a textField for the user to add a groupID during SignUp
- [x] chore S - implement add/editChore [2-3 hours]

####Week 4

Monday

- [ ] chore S - implement getOtherUsersInGroup [2-3 hours]
- [ ] chore S - implement getChoresInGroup [2-3 hours]
- [ ] chore S - implement deleteChore [2-3 hours]
- [ ] chore S - completeChore [2-3 hours]


Tuesday

- [ ] integrating FB - add/edit chore service fxn with detail chore VC [2-3h]
   - do almost all of this task in the prepare(forSegue:) function
- [ ] integrating FB - downloading chores data in all chores VC [1-2h]
   - mostly in viewDidLoad()

Wednesday

- [ ] deleting chores - delete button + outlet [few m]
- [ ] deleting chores - implement local delete function [1h]
- [ ] deleting chores - integrate with FB fxn implemented before


**** DONE WITH MVP!! ****

Wednesday

Thursday

Friday

####Week 5

_submitting to app store_
_prepare pitch for demo day_

Side/ Optional 
HousematesViewController
NextDueViewController


========
FIREBASE STRUCTURE
If not,
group id (group name is unique, there cannot be same group id)
^ used for putting users into the same household. 

- root
    - users
        - uid
            - username: "username"
            - group ID: "FIRST!"
    - groups 
        - group # 1 (ID = FIRST!)
            - user 1 uid: "username"
            - user 2 uid: "username"
        - group # 2 (ID = Dwight 108)
    - chores
        - group ID = FIRST!
            - chore uid
                - title
                - user
                - day of the week
                - completed
                    - date of beginning of week : true/false
             - chore #2 uid
             - chore #3 uid
        - group ID = Second




[Back to top ^](#)