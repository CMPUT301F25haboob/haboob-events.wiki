Welcome to the haboob-events wiki!

This is where we will store the story boards, and crc for project 1

# Terminology:

General Entrant Flow:

User joins waitList. 

**waitList** : The list containing users waiting for the lottery to happen.

Lottery happens!

if entrant **was** selected: 
- entrant is added to inviteList.
- inviteList entrants are notified of selection, are able to **accept** or **cancel** the invitation, 
_note that inviteList should be capped at event capacity_

- entrant is removed from waitList upon invitation
- on acceptance they are added to **enrolledList**
- on cancellation they are added to cancelledList

-----> if someone cancels from the invite list:
         
- another entrant from the waiting list is invited to the invite list



if entrant **was NOT** selected:
- entrant stays in waitList.






