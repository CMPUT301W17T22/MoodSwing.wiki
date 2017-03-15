## Current Questions
* For TA: For geolocation/google maps, should we be concerned with efficiency of battery usage? Or should accuracy be priority.
    **A:**
     ASK TA
* When editing a MoodEvent does it maintain its place in chronological order of the MoodHistory list?
    * **A:**
    * TODO: Ask on forum.

* Can you edit the location of a MoodEvent?
    * **A:**
    * TODO: Ask on forum.

* For the "within the last week" filter on the mood map, if a single user has more than one mood event within the last week, is the filter supposed to grab multiple events from the same user within the week? Or just the most recent event from the user in the last week?
    * **A:**
    * TODO: Ask question on forums.

* Is the participants's own mood displayed in the mood feed? Or just the most recent moods of the participants this participant follows? (assuming the latter)
    * **A:** 
    * Status: Posted on forum.

* Can a user filter moods by multiple things at the same time? Ex: can you filter by most recent week AND matching keyword AND emotional state all at once? **IMPORTANT**
    * **A:** 
    * Status: Posted on forum.

* Do users have passwords accounts etc? Do they have to create an account?
    * **A:** No passwords but can use a unique hash generated to identify the device used upon creation.
    * TODO: Decide on no passwords or unique hash.

## Answered Questions

* For posting things to the 301 ElasticSearch server, do we need to create our own Index, or is there one already assigned to our group? If we do have to create our own Index, does this need to be done within the scope of our app? 
    * **A:** Ken said we should create our own index ahead of time to use on the app. Our index will be cmput301w17t22, as suggested by Ken.

* When a follow request is denied - is it possible for the requester to re-request? Or should we have 2 option, 1 for deny and 1 for block (blocking future requests)?
    * **A:** blocking is not required but can be added as a WOW feature

* Can you only add your current locations or other locations as well?
    * **A:** Current location and only to a mood event the participant created.

* What API(s) should we use? Which are we allowed to use?
    * **A:** Any API is fine.

* Do the filters for the mood feed only display the mood events that apply or do the mood events that apply only come first? (i.e Filter is set to filter by sad mood events so only sad mood events are shown, or are all the sad mood events shown first with the rest underneath?) 
    * **A:** Only mood events that apply.