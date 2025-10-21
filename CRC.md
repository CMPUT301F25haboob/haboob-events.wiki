## User
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Has a Profile object that stores everything about the user including unique device id, delete self from app | Profile | // 01.07.01
| Can view events to join | EventsList | 
| Join/Leave a waitlist | WaitingList |
| Get notifications about events | TextNotification |
| Can view all notifications recieved | NotificationList |
| Can accept/decline lottery invites for events | LotteryNotification |
| Store event registry history, regardless of if selected or not | PastEventsList |

## Organizer
- Super Class: User

| Responsibility  | Collaborator |
| ------------- | ------------- |
| Has a profile and can do whatever a regular user can do | User, Profile |
| Manage their created events | Events, EventsList |	
| Can set/update poster for event | Poster |
| View entrant signup location and list of selected entrants | EntrantsList | 
| Send notifications to entrants (enrolled, cancelled, waiting) | TextNotification |
| Select winners of lottery, cancel invite to entrants who were selected but not enrolled | InviteList |
| View list of entrants who cancelled invite (or invite was cancelled) | CancelledList | 
| View list of entrants who are enrolled in event, export final list in CSV format | EnrolledList |


## Administrator
- Super Class: Organizer

| Responsibility  | Collaborator |
| ------------- | ------------- |
| Has a profile and can do everything a regular user can do | User, Profile |
| Can manage and create events | Organizer |
| remove events, profiles and images, organizer  | Events |	
| review logs of all notifications | AllNotificationsList |


## Profile 
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Store user device ID, username, email, optional phone number, geographical data, able to be deleted from database along with user | User | // 01.05.01


# Object-List/Collection Classes

## EntrantList
| Responsibility | Collaborator |
| ------------- | ------------- |
| Hold all entrants that have interacted with a specific event | Event, Entrant |
| Notify all entrants about their lottery status | TextNotification, Entrant |

## WaitingList
- Super Class: EntrantList

| Responsibility | Collaborator |
| ------------- | ------------- |
| Represents invited entrants applying for lottery | EntrantList, Event |
| Select a specified number of entrants to have won the lottery | EntrantList, Event |

## InviteList
- Super Class: EntrantList

| Responsibility | Collaborator |
| ------------- | ------------- |
| Represents invited entrants selected by lottery for an event | EntrantList, Event |


## CancelledList 
- Super Class: EntrantList

| Responsibility | Collaborator |
| ------------- | ------------- |
| Store entrants that have left the waiting list or did not sign up | EntrantList, Event |

## EnrolledList 
- Super Class: EntrantList

| Responsibility | Collaborator |
| ------------- | ------------- |
| Store entrants that have signed up and accepted their invite | EntrantList, InviteList, Event |


## EventTagsList
| Responsibility | Collaborators |
| -------------- | ------------- |
| Holds strings "tags" that are attached to the event | Event |


## EventsList
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Shows all events, able to be filtered based off availability and interest | Event, EventTagsList | // 01.01.04
| Can click on events to see their description and to signup for them | EventFragment |


## PastEventsList
| Responsibility | Collaborator |
| -------------- | ------------ |
| Shows user's past events they signed up for | EventsList, User |


## AllNotificationsList
| Responsibility | Collaborator |
| -------------- | ------------ |
| Stores all notifications sent by organizers | TextNotification, Organizer, Entrant |
| Administrator can see all notifications sent by all organizers | TextNotification, Organizer, Entrant, Administrator|


## NotificationList
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Stores user's notifications | TextNotification, User |
***


# Main Models
## Event
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Represents itself (criteria, guidelines, and selection process) formed by organizer, has enrollment period | Organizer |	
| Attached to certain tags to filter by interests | EventTagsList |
| Stores lists of users who signed up for the lottery/got selected/cancelled/enrolled | EntrantList, InviteList, CancelledList, EnrolledList |



## QRCode
| Responsibility | Collaborator |
| -------------- | ------------ |
| Represents self | Event |


## Poster
| Responsibility | Collaborator |
| -------------- | ------------ |
| Represents itself (the db path for poster file), has the ability to be updated | Event |


## TextNotification
| Responsibility  | Collaborator |
| ------------- | ------------- |
|  Represents self (includes a message, event, sender, date and time) | Event | 


## LotteryNotification
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Subclass of TextNotification that adds accept/decline button, shown to user's notifications list| TextNotification, NotificationList | // 01.05.02
| Notify/modify lists that have changed with accepting/declining | Event, InviteList, EnrolledList, CancelledList | 	


***
# Views

## EventFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Appears when event is clicked from list | EventList |
| Sign up/leave waitlist, display number of people/waitlist | Event, EntrantList | // 01.06.04, 01.06.02
| Has button to display QR code for event, display wait list count | QRCode |
