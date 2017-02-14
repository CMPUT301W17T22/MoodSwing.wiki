Welcome to the MoodSwing wiki!

Use cases go here.

Use Case 1 | Add a Mood Event |
---------------------|-------------------|
Use Case Name | AddMoodEvent |
Participating Actors | Participant |
Goal | To Add a New Mood Event  |
Trigger | The participant chooses the Add Mood Event option |
Precondition | The participant knows their mood. Optionally, the participant has a photo, a social situation, a reason why the mood event happened, a trigger for the mood event, and their current location. |
Postcondition | On success, user sees their mood feed with their new mood event on the top. |
---------------------|-------------------|
Basic Flow 1| App opens a form to add a mood, and to optionally add a photo, social situation, reason for the mood event, a trigger for the mood event, and their current location. |
2| Participant adds the information they want to the form. |
3| Participant presses Confirm button when they are done. |
4| App adds mood event to the app model. |
5| Participant is returned to their mood feed. |
---------------------|-------------------|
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