# Main Models

## User (abstract)
| Responsibility | Collaborator |
| :--- | :--- |
| Has a Profile object that stores everything about the user including unique device id (by device)| Profile | // 01.07.01


---

## Entrant
- Super Class: User

| Responsibility | Collaborator |
| :--- | :--- |
| Has a Profile object that stores everything about the user including unique device id (by device)| Profile | // 01.07.01
| Can view events to join | Event |
| Join/Leave a waitlist | Event |
| Get notifications about events | Notification |
| Can view all notifications recieved | |
| Can accept/decline lottery invites for events | |
| stores if user opted out of notifications, and store attribute | |
| Store event registry history, regardless of if selected or not | |

## Organizer
- Super Class: User

| Responsibility | Collaborator |
| :--- | :--- |
| Can create new events, and generate QR codes | Event, QRCode |
| Can manage their created events | Event |
| Can set/update poster for event | Poster |
| Can set certain tags for the event | PresetTags |
| View entrant signup location and list of selected entrants | Event |
| Send notifications to entrants (enrolled, cancelled, waiting, invited) | Notification, NotificationManager, Event |
| Select winners of lottery and cancel invite to entrants who were selected but not enrolled | Event |
| View list of entrants who are invited | Event |
| View list of entrants who are on waitingList| Event |
| View list of entrants who cancelled invite (or invite was cancelled) | Event |
| View list of entrants who are enrolled in event, export final list in CSV format | |

---

## AdminMainFragment
| Responsibility | Collaborator |
| :--- | :--- |
| Has a profile and can do everything a regular user can do | User, Profile |
| Can manage and join events | Event |
| View and remove events, images, users| Event, Users, Posters, Organizers |
| Review logs of all notifications sent by organizers | NotificationManager |

---

## Event
| Responsibility | Collaborator |
| :--- | :--- |
| Represents itself (criteria including geolocation requirements, dates and times, guidelines, current waiting list size and limit and selection process) formed by organizer, has enrollment period | Organizer |
| Attached to certain tags to filter by interests | PresetTags |
| Stores a QR code | QRCode |
| Stores a poster image | Poster |
| Adds/deletes a member who enrolled/left | |
| stores an arraylist of geolocations if needed | |
| Stores lists of users who signed up for the lottery/got selected/cancelled/enrolled | |
| Gets lottery selection called on self |  |

---

## EventsList
| Responsibility | Collaborator |
| :--- | :--- |
| In charge of pulling all related events from FireBase into an arraylist of local event objects | Event |
| Organizers interact with events lists to see their hosted events (current vs. upcoming) | Organizer |
| Entrants interact with events lists to see all open waitlists to join, updates the list to sync with db | Entrant |
| Used to filter events based on certain tags to display to entrants | PresetTags |

---

## LotterySampler
| Responsibility | Collaborator |
| :--- | :--- |
| Created when an organizer chooses to sample from their entrant waitinglist for their event | Organizer |
| Created when entrant declines the invite, gets declined by an organizer, or leaves the enrolled list | Organizer, Entrant |
| Sends out notifications to users about their lottery selection status (invited vs. not invited) | Notification | 

---

## QRCode
| Responsibility | Collaborator |
| :--- | :--- |
| Represents self | Event, Organizer, Entrant |

---

## Poster
| Responsibility | Collaborator |
| :--- | :--- |
| Represents itself (the db path for poster file), has the ability to be updated/deleted | Event, Organizer |

---

## PresetTags
| Responsibility | Collaborator |
| :--- | :--- |
| Stores the tags that organizers can add to events, and that entrants can search events by | Event, Organizer, Entrant |

---

## Notification
| Responsibility | Collaborator |
| :--- | :--- |
| Created by Organizers to be sent (by NotificationManager) to certain groups of entrants about different events | Event, Organizer, NotificationManager |
| Can be clicked once it's been formatted to entrant view to display the event related to Notification |  |

---

## NotificationManager
| Responsibility | Collaborator |
| :--- | :--- |
| Send out notification objects to Entrants (lists of entrants) from Organizers, for a certain event | Event, Organizer, Entrant, Notification |
| Can log notification objects for admins to access | AdminNotificationFragment |

***