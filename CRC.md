# Abstract Classes:
## Template Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| R1  | C1  |	
| R2  | C2  |

## User Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| represent anyone logging into app | C1  |
| stores the device id to log in (ANDROID_ID) |  | // 01.07.01

## List Class
| Responsibility | Collaborator |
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

## EntrantList
// subclass of list
| Responsibility | Collaborator |
| ------------- | ------------- |
| lottery sample a valid set of its list | Event |
| holds the entrants for a specific event |  |

## WaitingList Class
// subclass of list, what is its relation to EntrantList (if there is one)
// maybe has some way to identify if the entrant is accepted, declined, waiting etc..
| Responsibility | Collaborator |
| ------------- | ------------- |
| lottery sample a valid set of its list | Event |
| holds the entrants for a specific event |  |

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



## EventsList
| Responsibility  | Collaborator |
| ------------- | ------------- |
| able to be filtered based off availability and interest |  | // 01.01.04 this should be difficult needs many toggles and filters |  |
| // we need some way to have the entrant able to see the registered and not singed up events // 01.02.03 (history) |  |


## EventFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Appears when event is clicked from list | EventList |
| Sign up for event using button | Event |	
| Display wait list count | QR??  |
| Has button to display QR code for event | |
| Has button to join/leave waitlist | | 
| displays the stats (number on waitlist |  | // 01.05.04
| Has a button to sign up if selected? |  | //01.06.02 This one seems confusing but I think it is analogous to having 2 ways have doing the same thing, accepting invite, or going to page an signing up maybe


// US 01.05.02 As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event.
// where the hell are these notifications/ where are they stored/ how are they seen, like this do me means that they are able to be accepted from the notification itself not through the event page
## Notification
| Responsibility  | Collaborator |
| ------------- | ------------- |
|  Represents self (includes a message, event, and if it’s an invite to event) | NotificationList |	
|   | Event |
| // could be wrong, but could have function to notify given a notificationList or EntrantList |  |


## NotificationList
| Responsibility  | Collaborator |
| ------------- | ------------- |
|  Store notifications (objects)  | Notification |	
|   |  |










# Organizer Classes:
// Do we need QR class??? Need to research

Subclass of User
## Organizer Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage events | C1  |	
| View events | C2  |
| View entrant signup location | C3 | 
| Send notifications to entrants (enrolled, cancelled, waiting) | C4|
| Select winners of lottery | C5 |
| View list of selected entrants | C6 |
| View list of entrants who cancelled invite (or invite was cancelled) | C7 | 
| View list of entrants who are enrolled in event | C8 |
| Cancel invite to entrants who were selected but not enrolled | C9 |
| Export enrolled user list to CSV format | C10 |


## Notification Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Stores a list of users  | Administrator can see notifications  |	
| ability to notify all users in list  | C2  |
| stores the text to notify users|  |
| // how do we add logs for all notifications in the db |  |


## Poster Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| represents itself (the db path for poster file) | Event |
| ability to be updated, and stores the previous poster // or not have a backlog |  |


## EventView Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Display the event | EntrantList |
|  | 

## Notification Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
Administrator Classes:
//Subclass of User 
## Administrator Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| remove events, profiles and images, organizer  | Events |	
| browse events, profiles and images | User/Organizer (subclass) |
| review logs of all notifications | Poster |
|  | Notification |
