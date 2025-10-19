
## Template Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Resp 1  | Colab 1  |
| Resp 2  | Colab 2  |


## Administrator Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| remove events, profiles and images, organizer  | Event |	
| browse events, profiles and images | User/Organizer (subclass) |
| review logs of all notifications | Poster |
|  | Notification |


## Organizer Class
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage events | Event |	
| View events | Notification |
| View entrant signup location | Profile(For Geo-location?) | 
| Send notifications to entrants (enrolled, cancelled, waiting) | Entrant |
| Select winners of lottery | EntrantList |
| View list of selected entrants |  |
| View list of entrants who cancelled invite (or invite was cancelled) |  | 
| View list of entrants who are enrolled in event |  |
| Cancel invite to entrants who were selected but not enrolled |  |
| Export enrolled user list to CSV format |  |
