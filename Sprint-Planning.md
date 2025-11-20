# Sprint Planning - What we did throughout the week:

# **First Sprint**

## **Week 1**
| Name and CCID  | Work Done |
| ------------- | ------------- |
| Spencer (slukey) | Created skeleton classes for constructor arguments (QRCode/Poster etc), implemented functionality of Organizers being able to create new events, designed and implemented fragments, small fixes with login and EventsList. | 
| Owen (ogenge) | Began implementing the EventsList class, creating its initial structure and core foundations. I updated EventsList.java with methods including getEventByID(), filterEvents(), and getOrganizerEvents(), and I also added early JUnit tests. I created EventsListTest.java to test the list’s functionality outside of Firestore|
| David (dtyrrell)|  Created main fragment for entrant to view events, created adapter for image carousels in said fragment, created layout for joining the event after QR code scan. | 
| Jeff (madjeffrey) | Created Front end for the admin page, created content view for what an image and event should look like for the admin, connected the admin page to the profile page |
| Dan (dcdean) | Created user class. Added the splash screen for navigation purposes. Added user registration where user can register as an entrant or organizer. |
| Jamie | |


## **Week 2**
| Name and CCID  | Work Done |
| ------------- | ------------- |
| Spencer (slukey) | Made organizers able to see their different lists for events (Waiting, Invited, Enrolled, Cancelled), able to export all enrolled entrant IDs as a CSV file, created methods to remove a user from a list/the db, small bug and logic fixes | 
| Owen (ogenge) | Continued expanding EventsList by adding methods such as getEntrantEvents() and getEntrantWaitlistedEvents(). I refined existing methods, updated associated JUnit tests. This week was mainly focused on improving the data model and ensuring that the EventsList functionality was working reliably. |
| David (dtyrrell)|Updated image carousel/arrayAdapter logic to the new lists for enrolledEntrants and waitingEntrants, created firebase interactivity for leaving/joining events and waitlists, created comments + javadocs for entrant files, created searchbar and new fragment for browsing, searching and filtering waitlists.
| Jeff (madjeffrey) | Created Class UML, Connected the Front end for the Admin to the Database to be able to show the Images and Events. US03.04.01, US03.06.01, wrote javaDocs for the Admin Classes, refactor story board with new images, testing for AdminView and transitions |
| Dan (dcdean) | Implemented QR code functionality but was unable to test. Implemented lottery draw functionality - organizer can draw their lottery, and a new entrant will be drawn if one leaves. |
| Jamie | |


## **Week 3**
| Name and CCID  | Work Done |
| ------------- | ------------- |
| Spencer (slukey) | Made the EventViewerFragment display dynamic data about the event not just hardcoded details, fixed the lottery sampler logic so that you can only sample once the end date has passed, allowed for resampling on organizer side, other small improvements |
| Owen (ogenge) | I introduced getLiveEvents() to filter out events whose registration period had expired. I also added more Javadoc documentation across organizer-related classes. I added more organizer tests, improved JavaDocs throughout, and created test classes such as LotterySamplerTest.java. The week was focused on documentation, testing, and stabilizing the organizer and events logic.|
| David |Updated Buttons in EventViewerFragment, reviewed and merged Owen's notifications work into Dev|
| Jeff | |
| Dan (dcdean) | Nothing. |


## **Week 4**
| Name and CCID  | Work Done |
| ------------- | ------------- |
| Spencer (slukey) | |
| Owen (ogenge) | implemented the Notification class and began building the NotificationManager, updating the notification handling system and integrating it with entrant UI components. I completed the messaging dialogue that sends notifications to entrants in a specific list. I added features that notify users when they lose a lottery, win a lottery, or join/leave a waitlist, and I implemented a mute-notifications toggle. This week was heavily focused on polishing user-facing notification features and integrating them cleanly across the UI and backend. |
| David | |
| Jeff | |
| Dan | |