As of Project Part 5, this page currently includes 9 use cases that describe the basic functions of the MoodSwing app. Use cases 1-4 describe mood events, 4-5 describe requesting and accepting/declining follow requests, and use cases 7-9 describe viewing of mood events in various forms throughout the app. Use case 10 describes the wow factor regarding participant mood statistics.

Identifying actors: https://goo.gl/P7DiQJ, was used to brainstorm use cases.

These use cases are not final and are subject to change. All changes must be reflected in the Release Plan document.

## Table of Contents  
1. Add a Mood Event
2. View a Mood Event
3. Edit a Mood Event
4. Delete a Mood Event
5. Ask to Follow a Participant
6. Handle a Follow Request
7. View Mood Feed
8. View Mood History
9. View Mood Map
10. View Mood Statistics

***

Use Case 1 | Add a Mood Event |
---------------------|-------------------|
Use Case Name | AddMoodEvent |
Participating Actors | Participant |
Goal | To Add a New Mood Event |
Trigger | The participant chooses the Add Mood Event option |
Precondition | The participant knows their emotional state. Optionally, the participant also has a photo, a social situation, a reason why the mood event happened, a trigger for the mood event, and their current location. The participant is also logged in to their account. |
Postcondition | On success, participant sees their mood feed with their new mood event on the top. |
||
||
Basic Flow 1| App opens a form to add a mood, and to optionally add a photo, social situation, reason for the mood event, a trigger for the mood event, and their current location. |
2| Participant adds the information they want to the form. |
3| Participant presses Post button when they are done. |
4| App adds mood event to the app model with appropriate emoticons and view. |
5| Participant is returned to their mood feed. |
||
||
Exceptions 2.1| Participant adds a photo that is larger than 65536 bytes. |
2.1.1| Photo is compressed to appropriate size. |
2.2| Participant attempts to add a location, and no location is found. (No connection or system location disabled.) |
2.2.1| App shows error informing participant that their location was not found. |
3| No emotional state is entered for the mood event. (Emotional states are required.) |
3.1| App returns to and remains on step 2 until the participant either adds a mood or cancels. |
3.2.1| A trigger of the wrong length or format is entered |
3.2.2| App returns to and remains on step 2 until the participant fixes trigger or cancels. |
||
||
Qualities| Form for info entry has appropriate data entry fields. (Map for location, list of moods for emotional state, etc.). If participant is offline, mood event will be synchronized once connectivity is established. |
Constraints| There are a limited number of emotional states a participant can pick from. (Potential location constraints.), brief textual explanation is no more than 3 words or 20 characters long.  |
Includes||
Excludes||
Related Artifacts||
Notes| Ask about location requirements. That is, can the participant only use their current location, or can they choose any location?|
Open Issues||
<br /><br />



Use Case 2 | View A Mood Event |
---------------------|-------------------|
Use Case Name | ViewAMoodEvent |
Participating Actors | Participant |
Goal | Participant views more details of the mood event. This includes all the optional details of a mood event. |
Trigger | Participant choose a mood event from a mood history or their mood feed.  |
Precondition | Participant knows what mood event they would like to see more details about, they are logged in, and there must be a mood event to choose. |
Postcondition | On success, mood event details for the selected mood are displayed. Edit and delete options are displayed if the mood event is owned by the participant. |
||
||
Basic Flow 1| Participant selects a mood event to view more details about. |
2| App opens a page listing all details of the mood event, including who the mood was created by. Includes options to edit/delete mood event if created by the participant. |
||
||
Exceptions||
||
||
Qualities| When offline, participant is treated to appropriate message when trying to view a mood event that has not loaded fully or at all. Appropriate emoji and colours will display depending on the mood selected. Fields will disappear if they were left blank by the Mood Event's owner. |
Constraints| Participant must be online to properly view mood events in their entirety. Participant will not see edit or delete buttons if they are not creators of the Mood Event selected.|
Includes||
Excludes||
Related Artifacts| EditAMoodEvent, DeleteAMoodEvent. (A participant can edit or delete a mood event after viewing it. |
Notes||
Open Issues||
<br /><br />



Use Case 3 | Edit a Mood Event |
---------------------|-------------------|
Use Case Name | EditAMoodEvent|
Participating Actors | Participant |
Goal | Participant may change any details of their mood event. |
Trigger | Participant is viewing a mood event and chooses to edit that mood event. |
Precondition | Participant is viewing one of their mood events, and knows what they would like to change about it. The participant is also logged in. |
Postcondition | On success, the mood event is updated to match the info entered by the participant, and the participant is brought back to viewing the mood. |
||
||
Basic Flow 1| Participant chooses to edit a mood event of theirs while they are viewing it. |
2| App brings participant to a screen similar to the AddAMoodEvent screen but it is pre-populated with the information of the mood event chosen to edit. |
3| Participant changes the info of the mood event to what they want. |
4| Participant chooses to confirm their edits. |
5| Participant is returned to the screen viewing the mood event, now with the updated information. |
||
||
Exceptions 3.1| Participant adds a photo that is larger than 65536 bytes. |
3.1.1| App compresses image to acceptable size. |
3.2| Participant attempts to add their current location, and the location is not found. (No connection or system location disabled.) |
3.2.1| App shows error informing participant that their location was not found. |
3.2.2| App remains on step 3. |
3.3| No mood is entered for the mood event. (Moods are required.) |
3.3.1| App returns to and remains on step 3 until the participant either adds a mood or cancels. |
||
||
Qualities| When disconnected from the internet after viewing a mood event, any changed information is saved and synchronized once participant gains connectivity. |
Constraints| Brief textual explanation is no more than 3 words or 20 characters long. |
Includes||
Excludes||
Related Artifacts||
Notes||
Open Issues||
<br /><br />



Use Case 4 | Delete a Mood Event |
---------------------|-------------------|
Use Case Name | DeleteAMoodEvent |
Participating Actors | Participant |
Goal | Participant deletes one of their mood events. |
Trigger | Participant chooses to delete one of their mood events. |
Precondition | Participant is viewing a mood event they created and chooses to delete it while logged in to their account. |
Postcondition | On success, participant is returned to whichever view they selected to view a mood event from with confirmation message of deletion (ex: Mood Feed or Mood History). |
||
||
Basic Flow 1| Participant is viewing more details of a Mood Event they created.
2| Participant selects to delete the mood event.
3| Participant is prompted with a message asking to confirm that they want to delete. |
4| If participant cancels the deletion, they are returned to the view details screen for that mood event. |
5| If participant confirms the deletion, the app deletes the mood event. |
6| Upon successful completion of 3, the participant is returned to the screen they selected to view the mood event from. |
7| A confirmation message appears notifying participant of successful deletion.|
||
||
Qualities| If disconnected from the internet after viewing a mood event, information is saved and synchronized once participant gains connectivity. |
Constraints| Participants can only delete Mood Events they created.|
Includes||
Excludes||
Related Artifacts||
Notes||
Open Issues||
<br /><br />



Use Case 5 | Ask to Follow a Participant |
---------------------|-------------------|
Use Case Name |AskToFollow|
Participating Actors | Requesting Participant, Receiving Participant |
Goal | Requesting participant requests to follow receiving participant. |
Trigger | Requesting participant chooses to follow a participant. |
Precondition | Requesting participant knows username of receiving participant they wish to follow and is logged in to their account. |
Postcondition | On success, requesting participant is returned to previous view with confirmation message of the request, and the receiving participant is granted the ability to accept or deny the follow request. |
||
||
Basic Flow 1| App prompts requesting participant to enter username of receiving participant to follow. |
2| Requesting participant enters receiving participants username.|
3| After submitting username, receiving participant with that username receives follow request.|
4| Requesting participant is returned to their previous screen.|
||
||
Exceptions 2| Username does not exist. |
2.1| A message is displayed notifying requesting participant that the name they entered does not exist. |
2.2| Requesting participant must repeat 2 until a valid username is entered or they cancel. |
||
||
Exceptions 3| User is blocked by receiving participant. |
3.1| User is unable to follow the blocked participant. |
||
||
Qualities| App adds username to their following list once 2 is completed within two seconds.|
Constraints| Requesting participant is not allowed to add their own username or participants they are already following. Requesting participants cannot add users that have blocked them. Requesting participants can follow users they have blocked. Requesting participants cannot add users with which they have pending follow requests already. |
Includes||
Excludes||
Related Artifacts||
Notes||
Open Issues||
<br /><br />



Use Case 6 | Handle a Follow Request |
---------------------|-------------------|
Use Case Name | HandleFollowRequest |
Participating Actors | Requesting Participant, Receiving Participant |
Goal | Receiving participant either approves or rejects a follow request from the requesting participant. |
Trigger | Receiving participant receives notification of a follow request and chooses to view it. |
Precondition | Participant is logged in to their account. |
Postcondition | Requesting participant’s request is accepted or denied, and accordingly the requesting participant is able or not able to view the receiving participants mood events. |
||
||
Basic Flow 1| App prompts receiving participant with notification of request. |
2| Receiving participant accepts or denies request. |
3| Upon accept, receiving participant is added to requesting participants following list, and the receiving participant has follow request moved into list of users they follow. |
4| Upon rejection of request, request is removed. |
5| Receiving participant's Mood Events appear in Requesting participant's mood feed. |
||
||
Exceptions||
Qualities| |
Constraints||
Includes||
Excludes||
Related Artifacts||
Notes||
Open Issues||
<br /><br />





Use Case 7 | View Mood Feed |
---------------------|-------------------|
Use Case Name | ViewMoodFeed |
Participating Actors | Participant |
Goal | Participant views most recent mood events of the other participants they follow.  |
Trigger | Participant chooses to view Mood Feed. |
Precondition | Participant is logged in to their account. |
Postcondition | On success, appropriate mood events are displayed. |
||
||
Basic Flow 1| Participant navigates to the Mood Feed. |
2| The most recent mood event of the participants followed are displayed. |
3| Participant has the option to filter and sort their Mood Feed or clear all filters. |
4| If 3 occurs, appropriate Mood Feed values are displayed. |
||
||
Exceptions||
Qualities| Mood events are sorted by date and time in reverse chronological order, with the most recent being first, by default. Mood Events can be filtered to only show results in the past week. Mood Events can be filtered to only show results with a specific emotional state. Mood Events can be filtered to only show results with a matching keyword in the explanation or trigger text. If the participant is not following any other participant's, an appropriate message is displayed. |
Constraints| Participant’s own most recent mood event is not displayed, and only participants that have accepted the requesting participant’s follow request have their most recent moods displayed. |
Includes||
Excludes||
Related Artifacts||
Notes||
Open Issues||
<br /><br />



Use Case 8 | View Mood History |
---------------------|-------------------|
Use Case Name | ViewMoodHistory |
Participating Actors | Participant |
Goal | Participant views their mood history as a list in reverse chronological order. |
Trigger | Participant chooses to view their Mood History, |
Precondition | Participant is logged in to their account |
Postcondition | On success, Participant’s Mood Events displayed. |
||
||
Basic Flow 1| Participant navigates to their Mood History. |
2| All mood events of the Participant are displayed. |
3| Participant has option to filter and sort Mood History values |
4| If 3 occurs, appropriate Mood History values are displayed|
||
||
Exceptions||
Qualities| Mood events are sorted by date and time in reverse chronological order by default. Mood events can be filtered to only show results in most recent week, mood events can be filtered to only show results with specific emotional state, mood events can be filtered to only show results with a matching keyword in the explanation or trigger text. If the participant does not have any mood events, an appropriate message is displayed. |
Constraints | Only the participant’s own mood events are displayed. |
Includes||
Excludes||
Related Artifacts||
Notes||
Open Issues||
<br /><br />

Use Case 9 |View Mood Map|
---------------------|-------------------|
Use Case Name | ViewMoodMap |
Participating Actors | Participant |
Goal | Participant views mood events on a geographical map. |
Trigger | Participant chooses to view their mood map.|
Precondition | The participant is logged in to their account. |
Postcondition | Mood events are returned on mood map |
||
||
Basic Flow 1| Participant navigates to the map of mood events. |
2| A map of mood events from the participant’s mood history is displayed. |
3| Participant may also choose to view a map of most recent mood events from other followed participants. |
4| Participant may also choose to view a map of most recent mood events of other participants within 5km of current location. |
||
||
Exceptions 2| Participant’s location is not found. |
2.1| Application notifies participant of error and closes mood map. |
||
||
Qualities| App shows emotional states and usernames (if applicable) of mood events nearby. App loads appropriate mood events within 5 seconds. App should be able to recognize when there are no mood events on the map and display an appropriate message. |
Constraints| All emotional states shown must have locations attached. Participant must have all required location services enabled and working to view map. |
Includes||
Excludes||
Related Artifacts||
Notes| Should the map just close if the location is not found? Or should it just sit there unpopulated? |
Open Issues||
<br /><br />

Use Case 10 | View Mood Statistics |
---------------------|-------------------|
Use Case Name | View Mood Statistic |
Participating Actors | Participant |
Goal | To View Mood Statistics for a participant |
Trigger | The participant chooses the View Mood Statistic Button |
Precondition | The participant wants to know their statistics regarding number of followers and participants they are currently following. The participant also wants to see their most viewed emotional state used and social situation. The participant is also logged in to their account. |
Postcondition | On success, participant sees the above statistics |
||
||
Basic Flow 1| App takes participant to the view to see their statistics. |
||
||
Exceptions | 
||
Qualities| Information is displayed and separated appropriately for view. A graph is provided to display most used emotion.  |
Constraints| Participants can only view their own statistics  |
Includes||
Excludes||
Related Artifacts||
Notes| |
Open Issues||
<br /><br />