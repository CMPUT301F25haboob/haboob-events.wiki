# Main Models

## User
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Has a Profile object that stores everything about the user including unique device id (by device)| Profile | // 01.07.01
| can update or delete profile | Profile |
| Can view events to join | EventsList | 
| Join/Leave a waitlist | WaitingList, Event |
| Get notifications about events | TextNotification |
| Can view all notifications recieved | NotificationList |
| Can accept/decline lottery invites for events | LotteryNotification |
| stores if user opted out of notifications, and store attribute | |
| Store event registry history, regardless of if selected or not | PastEventsList |


## Organizer
- Super Class: User

| Responsibility  | Collaborator |
| ------------- | ------------- |
| Has a profile and can do whatever a regular user can do | User, Profile |
| create a new event, and generate QR code | Event, EventsList, QRCode |
| Manage their created events | Events, EventsList |	
| Can set/update poster for event | Poster |
| View entrant signup location and list of selected entrants | EntrantsList | 
| Send notifications to entrants (enrolled, cancelled, waiting, invited) | TextNotification, LotteryNotification, Event, EntrantList, InviteList, CancelledList, EnrolledList, WaitingList |
| Select winners of lottery and cancel invite to entrants who were selected but not enrolled | Event, EntrantList, InviteList, CancelledList, EnrolledList, WaitingList |
| View list of entrants who are invited | Event, InvitedList | 
| View list of entrants who are on waitingList| Event, WaitingList | 
| View list of entrants who cancelled invite (or invite was cancelled) | Event, CancelledList | 
| View list of entrants who are enrolled in event, export final list in CSV format | Event, EnrolledList |


## Administrator
- Super Class: Organizer

| Responsibility  | Collaborator |
| ------------- | ------------- |
| Has a profile and can do everything a regular user can do | User, Profile |
| Can manage and create events | Organizer |
| view and remove events, profiles and images, organizer  | Events, Users, Posters, Organizers |	
| review logs of all notifications | AllNotificationsList |


## Profile 
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Store user device ID, username, email, optional phone number, geographical data, able to be deleted from database along with user | User | // 01.05.01

## Event
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Represents itself (criteria including geolocation requirements, dates and times, guidelines, current waiting list size and limit and selection process) formed by organizer, has enrollment period | Organizer |	
| Attached to certain tags to filter by interests | EventTagsList |
| Stores lists of users who signed up for the lottery/got selected/cancelled/enrolled | EntrantList, InviteList, CancelledList, EnrolledList |
| calls lottery selection on WaitingList (pass in number of winners) who will have won lottery and updates InviteList | WaitingList, InviteList, Event |
| send notification to subset of EntrantList (waiting, invited, enrolled, cancelled, text or lottery notifcation) | EntrantList, TextNotification |
| stores a QR code | QRCode |
| stores a poster image | Poster |
| add a member who enrolled | InviteList, EnrolledList |
| stores a map if geolocation requirements need it | Map |

## Map
| Responsibility | Collaborator |
| -------------- | ------------ |
| represent itself/ stores the Geo-location of entrants for an EntrantList | Event, EntratnList |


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
- subclass of TextNotification

| Responsibility  | Collaborator |
| ------------- | ------------- |
| ability to call functions to accept or decline an event with buttons shown to user's notifications list| TextNotification, NotificationList, Event, InviteList, EnrolledList, CancelledList, WaitingList | // 01.05.02
| Notify/modify lists that have changed with accepting/declining | Event, InviteList, EnrolledList, CancelledList | 	


# Object-List/Collection Classes

## EntrantList
| Responsibility | Collaborator |
| ------------- | ------------- |
| Hold all entrants id and their location that have interacted with a specific event | Event, Entrant |
| Notify all entrants about their lottery status | TextNotification, Entrant |

## WaitingList
- Super Class: EntrantList

| Responsibility | Collaborator |
| ------------- | ------------- |
| Represents invited entrants applying for lottery | EntrantList, Event |
| select a subset of winners, removes them from this list and returns the list | Event |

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
| Shows user's past events they signed up for weather selected or not | EventsList, User |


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
# Views

## EventFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Appears when event is clicked from list | EventList |
| Displays all of its own information | Event |
| Sign up/leave waitlist, display number of people/waitlist | Event, EntrantList | // 01.06.04, 01.06.02
| Has button to display QR code for event, display wait list count | QRCode |
| display of the map | Map |

## EventListFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Display a list of Events | EventList |
| if clicked then changes to that EventFragment | EventFragment |

## UserFrament
| Responsibility  | Collaborator |
| ------------- | ------------- |
| displays all pertinent information about the user to be updated | User |


