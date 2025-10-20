( this is the size 2 title)
## Template Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| R1  | C1  |	
| R2  | C2  |

# Abstract Classes:

## User Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| represent anyone logging into app | C1  |
| stores the device id to log in (ANDROID_ID) |  | // 01.07.01

// do we really need this?
## List Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| update the database |  |
| stores a list of a specific class |  |
| remove element from list and db |  |

# Entrant Classes:

## Entrant
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Store a profile object  | Profile  |
| Store preference of muting/unmuting notifications | EventsList | 
| Join/leave a waitlist  | |	
| Accept/Decline lottery selection |  |
| Remove itself from the app |  |
| Store history of events registered for, and regardless if they were selected or not |  |
| stores a notification list, if not muted |  | 

## EntrantList
// subclass of list
| Responsibility | Collaborator |
| ------------- | ------------- |
| Hold all entrants that have interacted with a specific event | Event |
| Notify all entrants param: notification object |  |
| add and remove entrants from the list  |  | 

## WaitingList 
// subclass of EntrantList
| Responsibility | Collaborator |
| ------------- | ------------- |
| lottery sample a valid set of its list | Event |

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
| Store user device ID  | Entrant |	
| Store user name  |  |
| Store user email  |  |
| Store optional phone #  |  |
| able to be deleted from the db |  | // 01.05.01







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


## EventFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Appears when event is clicked from list | EventList |
| Sign up for event using button | Event |	
| Display wait list count | QR??  |
| Has button to display QR code for event | |
| Has button to join/leave waitlist | | 
| displays the stats (number on waitlist |  | // 01.05.04
| Has a button to sign up if selected |  | //01.06.02 This one seems confusing but I think it is analogous to having 2 ways have doing the same thing, accepting invite, or going to page an signing up maybe















// US 01.05.02 As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event.
// where the hell are these notifications/ where are they stored/ how are they seen, like this do me means that they are able to be accepted from the notification itself not through the event page	


## TextNotification
| Responsibility  | Collaborator |
| ------------- | ------------- |
|  Represents self (includes a message, event, sender, date and time) |  Event | 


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

// Subclass of Entrant
## Organizer
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage their created events | Events |	
| View entrant signup location | EventsList | 
| Send notifications to entrants (enrolled, cancelled, waiting) | Profile |
| Select winners of lottery | C5 |
| View list of selected entrants | C6 |
| View list of entrants who cancelled invite (or invite was cancelled) | C7 | 
| View list of entrants who are enrolled in event | C8 |
| Cancel invite to entrants who were selected but not enrolled | C9 |
| Export enrolled user list to CSV format | C10 |
| Store a profile object  |  |
| Store preference of muting/unmuting notifications | | 
| Join/leave a waitlist  | |	
| Accept/Decline lottery selection |  |
| Remove itself from the app |  |
| Store history of events registered for, and regardless if they were selected or not |  |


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
## Administrator Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| remove events, profiles and images, organizer  | Events |	
| browse events, profiles and images | User/Organizer (subclass) |
| review logs of all notifications | Poster |
|  | Notification |
