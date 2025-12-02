# Sprint Planning - What we did throughout the week:

# **First Sprint**

## **Week 1**
| Name and CCID  | Work Done |
| ------------- | ------------- |
| Spencer (slukey) | Created skeleton classes for constructor arguments (QRCode/Poster etc), implemented functionality of Organizers being able to create new events, designed and implemented fragments, small fixes with login and EventsList. | 
| Owen (ogenge) | I implemented the initial EventsList class, adding core methods such as getEventByID(), filterEvents(), and organizer/entrant event retrieval. I created and updated EventsListTest.java to check functionality outside Firestore and refined the class through several updates.|
| David (dtyrrell)|  Created main fragment for entrant to view events, created adapter for image carousels in said fragment, created layout for joining the event after QR code scan. | 
| Jeff (madjeffrey) | Created Front end for the admin page, created content view for what an image and event should look like for the admin, connected the admin page to the profile page |
| Dan (dcdean) | Created user class. Added the splash screen for navigation purposes. Added user registration where user can register as an entrant or organizer. |
| Jamie | |


## **Week 2**
| Name and CCID  | Work Done |
| ------------- | ------------- |
| Spencer (slukey) | Made organizers able to see their different lists for events (Waiting, Invited, Enrolled, Cancelled), able to export all enrolled entrant IDs as a CSV file, created methods to remove a user from a list/the db, small bug and logic fixes | 
| Owen (ogenge) | I added getLiveEvents() and ensured outdated events were filtered correctly. I wrote JavaDocs across organizer-related classes, created additional tests including LotterySamplerTest.java. This week focused on improving documentation, test coverage, and stability in the EventsList logic. |
| David (dtyrrell)|Updated image carousel/arrayAdapter logic to the new lists for enrolledEntrants and waitingEntrants, created firebase interactivity for leaving/joining events and waitlists, created comments + javadocs for entrant files, created searchbar and new fragment for browsing, searching and filtering waitlists.
| Jeff (madjeffrey) | Created Class UML, Connected the Front end for the Admin to the Database to be able to show the Images and Events. US03.04.01, US03.06.01, wrote javaDocs for the Admin Classes, refactor story board with new images, testing for AdminView and transitions |
| Dan (dcdean) | Implemented QR code functionality but was unable to test. Implemented lottery draw functionality - organizer can draw their lottery, and a new entrant will be drawn if one leaves. |
| Jamie | |


## **Week 3**
| Name and CCID  | Work Done |
| ------------- | ------------- |
| Spencer (slukey) | Made the EventViewerFragment display dynamic data about the event not just hardcoded details, fixed the lottery sampler logic so that you can only sample once the end date has passed, allowed for resampling on organizer side, other small improvements |
| Owen (ogenge) | I built the full notification system, implementing the Notification class, NotificationManager, and integrating notifications throughout the entrant UI. I added features that notify users when they win or lose lotteries or join/leave waitlists. I finished the week by adding a mute-notifications toggle and ensuring all notification flows worked smoothly.|
| David (dtyrrell) |Updated Buttons in EventViewerFragment, reviewed and merged Owen's notifications work into Dev|
| Jeff (madjeffrey) | Worked on showing all the users for the admin. US-03.05.01, then being able to delete any user from the database. The admin is able to see the details of the user ie its profile |
| Dan (dcdean) | Nothing. |


## **Week 4**
| Name and CCID  | Work Done |
| ------------- | ------------- |
| Spencer (slukey) | Finished working on resampling from the Entrant view, made some small fixes, started researching/implementing how to get a map into our app. |
| Owen (ogenge) | Nothing |
| David (dtyrrell) | Implemented logic for clicking on a notification. When a notification is clicked, it now takes you to the event page and setButtons() and checkUserStatus() changes the buttons to reflect the current user status (enrolled, in waitlist, invited, cancelled). Also updates firebase to reflect button changes. |
| Jeff (madjeffrey) | Started on showing all notifications for the admin US-03.08.01, finished it and then did showing the specific events and their details |
| Dan (dcdean) | First and last name can no longer contain numbers. User must enter a valid email. These changes were made to both registration and profile updating.<br> Deleting a profile will now propagate through all events and delete the users device id from all lists.<br> Added event history. Note: I want to move the button to the EntrantMainFragment view if possible (maybe).<br> Fixed the “Open Waitlists” search mechanism to correctly navigate to the event fragment when an item is clicked. A user can now properly accept their event invitation from the “My Waitlist” carousel. Button hiding and navigation improvements also have been made.<br> Added some QOL for when a user is invited to an event:<br> If a user is in a waiting list and gets an invitation, they event will move to the front of their “My Waitlist” carousel and show a red dot in the top left corner, indicating a change in status.<br> Started adding the ability for users to decline their invitation. Buttons and UI are implemented. Logic still needs to be finished |


## **Week 5**
| Name and CCID  | Work Done |
| ------------- | ------------- |
| Spencer (slukey) | Finished up last user stories - GeoLocationData and poster implementation. Made UI improvements to make design consistent and user-friendly throughout the organizer screens. Finished up the other deliverables |
| Owen (ogenge) | I began implementation on the poster feature, building the edit poster fragment, integrating Cloudinary image saving, and getting posters fully functional. I also cleaned up some UI, fixing the Event View layout, updating entrant event views, adjusting text colours, and improving the organizer screen. I also worked on Organizer java docs and tests. |
| David (dtyrrell) | Updated filtering so we can now filter waitlists by our preset tags - US 01.01.04 — Filter events, created MockFirebaseTests to test onCompleteListeners, correctly saving/setting Event attributes, and handling edge cases like empty events, and more. Updated leaving event button with “are you sure” popup dialog, Updated toasts for joining event(accepting invite), leaving event, declining invitation, joining waitlist, leaving waitlist, Updated user status when enrolled in events.|
| Jeff (madjeffrey) | Worked on generating javadocs for entire project, did story board for admin views. Did more testing for admin. Completed it so that you are able to remove events and images from the database as an admin 03.01.01 & 03.03.01, worked on javadocs and testing the repo|
| Dan (dcdean) | Added functionality to the “Decline Invitation” button (completed US 01.05.03 - User Registration Decline). Made some UI improvements on the the entrant side regarding displayed events, etc. |