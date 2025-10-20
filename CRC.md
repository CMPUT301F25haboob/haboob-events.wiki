( this is the size 2 title)
## Template Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| R1  | C1  |	
| R2  | C2  |

# Abstract Class

## User Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Has a Profile object that stores everything about the user including unique device id, delete self from app | Profile | // 01.07.01
| Can view events to join | EventsList | 
| Join/Leave a waitlist | WaitingList |
| Get notifications about events | TextNotification |
| Can view all notifications recieved | NotificationList |
| Can accept/decline lottery invites for events | LotteryNotification |
| Store event registry history, regardless of if selected or not | PastEventsList |


# Subclasses of Users

## Organizer
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Has a profile and can do whatever a regular user can do | User, Profile |
| Manage their created events | Events |	
| View entrant signup location | EventsList | 
| Send notifications to entrants (enrolled, cancelled, waiting) | TextNotification |
| Select winners of lottery, cancel invite to entrants who were selected but not enrolled | InviteList |
| View list of selected entrants | EntrantList |
| View list of entrants who cancelled invite (or invite was cancelled) | CancelledList | 
| View list of entrants who are enrolled in event, export final list in CSV format | EnrolledList |


## Administrator Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Has a profile and can do everything a regular user can do | User, Profile |
| Can manage and create events | Organizer |
| remove events, profiles and images, organizer  | Events |	
| review logs of all notifications | Poster |
|  | Notification |


// do we really need this? NEED TO WORK ON STILL
## List Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| update the database and screen |  |



## EntrantList
// subclass of list
| Responsibility | Collaborator |
| ------------- | ------------- |
| Hold all entrants that have interacted with a specific event | Event |
| Notify all entrants param: notification object |  |
| add and remove entrants from the list  |  | 


## InviteList
// subclass of EntrantList
| Responsibility | Collaborator |
| ------------- | ------------- |
| represents invited entrants for an event |  EntrantList |
| if they accept transfer to EnrolledList |  EnrolledList |


## CancelledList 
// subclass of EntrantList
| Responsibility | Collaborator |
| ------------- | ------------- |
| Store entrants that have left the waiting list or did not sign up | Entrant List |


// should we store geo location here
## Profile 
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Store user device ID, username, email, optional phone number, geographical data, able to be deleted from database along with User  | User | // 01.05.01


## Event
| Responsibility  | Collaborator |
| ------------- | ------------- |
| represents itself (criteria, guidelines, and selection process) // 01.05.05 |  |	
| attached to certain tags to filter by interests | |
| attached to certain dates/times to filter by availability | |
| store organizer for special permissions |  |
| stores an EntrantList, InviteList, CanceledList, EnrolledList |  |

## EventsList
| Responsibility  | Collaborator |
| ------------- | ------------- |
| able to be filtered based off availability and interest / 01.01.04 this should be difficult needs many toggles and filters|  |
| user event history |  |


## PastEventsList
| Responsibility | Collaborator |
| -------------- | ------------ |
| Shows user's past events they signed up for | EventsList, User |

## EventFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Appears when event is clicked from list | EventList |
| Sign up/leave waitlist, display number of people/waitlist | Event | // 01.06.04
| Has button to display QR code for event, display wait list count | QR |
| Has a button to sign up if selected |  | //01.06.02 This one seems confusing but I think it is analogous to having 2 ways have doing the same thing, accepting invite, or going to page an signing up maybe















// US 01.05.02 As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event.
// where the hell are these notifications/ where are they stored/ how are they seen, like this do me means that they are able to be accepted from the notification itself not through the event page	


## TextNotification
| Responsibility  | Collaborator |
| ------------- | ------------- |
|  Represents self (includes a message, event, sender, date and time) | Event | 


// Subclass of TextNotification that adds accept/decline buttons
## LotteryNotification
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Have accept and Decline buttons  | NotificationList |	
| Notify/modify lists that have changed with accepting/declining | Event |
|  | InviteList |
|  | EnrolledList |
|  | CancelledList |


## NotificationList
| Responsibility  | Collaborator |
| ------------- | ------------- |
|  Store notifications (objects) | Notification |	
|  //low risk sort notifications | User |



# Organizer Classes:
// Do we need QR class??? Need to research


## Poster Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| represents itself (the db path for poster file) | Event |
| ability to be updated, and stores the previous poster // or not have a backlog |  |


// do we need this?
## EventView Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Display the event | EntrantList |
|  | 

// WE NEED A CREATENEWEVENT class
// This will inherit from the Event class but will have some unique buttons
// Once created, this should just create a new Event object (so this class should just be a channel for organizers to create new events)
## CreateNewEvent Class
| Responsibility  | Collaborator |
| ------------- | ------------- |

# Administrator Classes:
//Subclass of User 

