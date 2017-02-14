
Use Case 1 | Add a Mood Event |
---------------------|-------------------|
Use Case Name | AddMoodEvent |
Participating Actors | Participant |
Goal | To Add a New Mood Event  |
Trigger | The participant chooses the Add Mood Event option |
Precondition | The participant knows their mood. Optionally, the participant has a photo, a social situation, a reason why the mood event happened, a trigger for the mood event, and their current location. |
Postcondition | On success, user sees their mood feed with their new mood event on the top. |
||
Basic Flow 1| App opens a form to add a mood, and to optionally add a photo, social situation, reason for the mood event, a trigger for the mood event, and their current location. |
2| Participant adds the information they want to the form. |
3| Participant presses Confirm button when they are done. |
4| App adds mood event to the app model. |
5| Participant is returned to their mood feed. |
|-------------------|
Exceptions 2.1| Participant adds a photo that is larger than 65536 bytes. |
2.1.1| App shows error informing participant that the photo is too large. |
2.1.2| App remains on step 2. |
2.2| Participant attempts to add a location, and no location is found. (No connection or system location disabled.) |
2.2.1| App shows error informing participant that their location was not found. |
3| No mood is entered for the mood event. (Moods are required.) |
3.1| App returns to and remains on step 2 until the participant either adds a mood or cancels. |
---------------------|-------------------|
Qualities| Form for mood entry has appropriate data entry fields. (Map for location, list of moods for mood, etc.) |
Constraints| There are a limited number of moods a user can pick from. (Potential location constraints.)  |
Includes||
Excludes||
Related Artifacts||
Notes| Ask about location requirements. That is, can the participant only use their current location, or can they choose any location?|
Open Issues||









Use Case 2 | View A Mood Event |
---------------------|-------------------|
Use Case Name | ViewAMoodEvent |
Participating Actors |Participant |
Goal | Participant views more details of the mood event. This includes all the optional details of a mood event. |
Trigger | Participant choose a mood event  from a mood history or their mood feed.  |
Precondition | Participant knows what mood event they would like to see more details about. |
Postcondition | On success, mood event details for the selected mood are displayed. |
||
||
Basic Flow 1| Participant selects a mood event to view more details about. |
2| App opens a page listing all details of the mood event, including who the mood was created by. |
||
||
Exceptions||
||
||
Qualities| When offline, information is saved and synchronized once participant gains connectivity|
Constraints| Participant only has option to view and delete mood event if they originally created it. |
Includes||
Excludes||
Related Artifacts| EditAMood, DeleteAMood |
Notes||
Open Issues||






Use Case 3 | Edit a Mood Event |
---------------------|-------------------|
Use Case Name | EditAMoodEvent|
Participating Actors | Participant |
Goal | Participant may change any details of their mood event. |
Trigger | Participant is viewing a mood event and chooses to edit that mood event. |
Precondition | Participant is viewing one of their mood events, and knows what they would like to change about it. |
Postcondition | On success, the mood event is updated to match the info entered by the participant, and the participant is brought back to viewing the mood. |
||
||
Basic Flow 1| Participant chooses to edit a mood event of theirs while they are viewing it. |
2| App brings user to a screen similar to the AddAMoodEvent screen but it is pre-populated with the information of the mood event chosen to edit. |
3| User changes the info of the mood event to what they want. |
4| User chooses to confirm their edits. |
5| User is returned to the screen viewing the mood event, now with the updated information. |
||
||
Exceptions 3.1| Participant adds a photo that is larger than 65536 bytes. |
3.1.1| App shows error informing participant that the photo is too large. |
3.1.2| App remains on step 3. |
3.2| Participant attempts to add their current location, and the location is not found. (No connection or system location disabled.) |
3.2.1| App shows error informing participant that their location was not found. |
3.2.2| App remains on step 3. |
3.3| No mood is entered for the mood event. (Moods are required.) |
3.3.1| App returns to and remains on step 3 until the participant either adds a mood or cancels. |
||
||
Qualities| When offline, information is saved and synchronized once participant gains connectivity. |
Constraints| |
Includes||
Excludes||
Related Artifacts||
Notes||
Open Issues||










Use Case 4 | Delete a Mood Event |
---------------------|-------------------|
Use Case Name | DeleteAMoodEvent |
Participating Actors | Participant |
Goal | Participant may delete one of their mood events. |
Trigger | Participant is viewing a mood event that they created and would like to delete it. |
Precondition | Participant must be viewing a mood they created. |
Postcondition | On success, participant is returned to whichever view they selected to view a mood event from with confirmation message. |
||
||
Basic Flow 1| Participant is prompted with a message asking to confirm they want to delete |
2| If participant cancels the delete, they are returned to the view details screen for that mood. |
3| If participant decides to delete, the system deletes the mood. |
4| Upon successful completion of 3, participant is returned to the screen they selected to view Mood Event details from. |
5| A confirmation message appears notifying participant of successful deletion.|
||
||
Qualities|When offline, information is saved and synchronized once participant gains connectivity.|
Constraints| |
Includes||
Excludes||
Related Artifacts||
Notes||
Open Issues||





Use Case 5 | Ask to Follow a Participant |
---------------------|-------------------|
Use Case Name |AskToFollow|
Participating Actors | Following Participant, Follower Participant |
Goal | Participant requests to follow another participant |
Trigger | Participant chooses option to follow a participant |
Precondition | Participant knows username of fellow participant they wish to follow. |
Postcondition | On success, participant is returned to previous view with confirmation message,  other participant is granted ability to accept or deny follow request. |
||
||
Basic Flow 1| System prompts participant to enter username of participant to follow. |
2| Participant enters desired username.|
3| After submitting username, participant with that username receives follow request.|
4| Current participant is returned to their previous screen.|
||
||
Exceptions 2|Username does not exist. |
2.1| A message is displayed notifying participant of non-existent name. |
2.2| User most repeat 2 until a valid username is entered|
||
||
Qualities|System adds username once 2 is completed within two seconds.|
Constraints| User may not be allowed to add their own username. |
Includes||
Excludes||
Related Artifacts||
Notes||
Open Issues||