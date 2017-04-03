# Welcome to the MoodSwing Glossary and Code Reuse Page!

## General Rules for the Wiki
* MoodSwing is one word with innercaps. It is **MoodSwing**, not Mood Swing, not Moodswing, not moodswing, not mood swing, not Mood_Swing, not Mood_swing, not Mood-Swing.

* All user definitions and app definitions are to be lower case and separated by a space when referred to in text. Example: "The participant creates a new mood event and selects their desired location, photograph, emotional state, and mood rating." In this glossary, they are uppercase because they are titles which is okay. They are allowed to have innercaps in code only.


## User Definitions

* **User** - A person who uses the app, identified by their username.
    * *Has* a unique username.
* **Participant** - An end user of the app. Someone who uses the general functions of the app.
    * *Is a* user.
    * *Has a* mood history.
    * *Can* Add a mood event to their mood history.
    * *Can* View a mood event.
* **Requesting Participant** - A participant who is requesting to follow a (receiving) participant.
    * *Is a* Participant.
* **Receiving Participant** - A participant who is receiving a follow request from another (requesting) participant.
    * *Is a* Participant.
* **Following Participant** - A participant who is following a followed participant. This means the following participant receives mood events in their mood feed and mood map from the followed participant.
    * *Is a* Participant.
* **Followed Participant** - A participant who is being followed by a following participant. They do not receive mood events from the following participant, unless they follow them back.
    * *Is a* Participant.

***

## App Word Definitions
* **Mood Event** - A unit of information that can be created by a participant describing a particular instance of how the participant is feeling and why.
    * *Has* an emotional state.
    * *Has* a date (the current date upon creation).
    * *Can Have* a trigger.
    * *Can Have* a social situation.
    * *Can Have* a photograph.
    * *Can Have* a location.

* **Emotional State** - Describes the mood of a participant.
    * Chosen from a pre-determined list of moods.
    * Represented by an emoticon and color that matches the mood. (Angry, sad, disgusted, etc.)

* **Trigger** - Short text description of what triggered the mood event.
    * No more than 20 characters or 3 words.

* **Social Situation** - The social situation of a Mood Event. 
    * The number of people present at the time of the Mood Event.

* **Photograph** - An image attached to a Mood Event.
    * Under 65536 bytes.

* **Location** - The physical location that a mood event took place.
    * The current location of the participant when the mood event is created.

* **Marker** - A visual representation of a mood displayed on a map.
    * Appearance corresponds to the type of mood.

* **Follow/Following** - Choosing to receive updates about mood events from a given user.
    * Requesting participant must receive confirmation from receiving participant.

* **Mood History** - The past mood events of the participant using the app.
    * *Has* the past mood events of the participant using the app (can be empty).
    * Allows a participant to view their past mood events.

* **Mood Feed** - A participant's view of the most recent mood events of the participants they are following.
    * Displays only partial information for each mood event.
    * Can be filtered by most recent (within a week), emotional state, or by a keyword contained in the mood event's trigger or explanation text.

* **Mood History** - A participant's view of their own past mood events.
    * Displays only partial information of each mood event.
    * Can be filtered by most recent within a week, or mood events of a particular emotional state, or by a keyword contained in the mood event's trigger or explanation text.

* **Mood Map** - A geographic view of mood events which represents mood events' locations as pins on a map.
    * Displays limited information for each mood event.
    * Pins are the designated color for the emotional state of the mood event.

## Wiki Word Definitions
* **App** - An app is a software application designed to run on mobile devices such as smartphones and tablet computers.

* **Use Case** - A list of actions/events defining the interactions between an actor and a system to achieve a goal.

* **User Story** - Captures a description of a software feature from a user-end perspective. The user story describes the type of user, what they want and why. A user story helps to create a simplified description of a requirement.

***
## Links to Related or Competitive Products
* https://twitter.com/
* https://www.facebook.com/
* http://www.moodpanda.com/OnlineMoodTracker.aspx
* http://www.emotiontracker.fi/
* http://www.healthyplace.com/mood-journal/
* https://www.moodtracker.com/

## Useful Informational Links
* https://www.psychologytoday.com/blog/fulfillment-any-age/201205/the-complete-guide-understanding-your-emotions
* http://www.how-to-meditate.org/
* https://www.somaticvision.com/products
* https://www.dartmouth.edu/~healthed/


***
## References and Reuse:
* **"App" definition** - https://en.wikipedia.org/wiki/Mobile_app
    * grab date: 15-02-2017

* **"Use Case" definition** - https://en.wikipedia.org/wiki/Use_case
    * grab date: 15-02-2017

* **"User Story" definition** - http://searchsoftwarequality.techtarget.com/definition/user-story
    * author(s): Margaret Rouse, Yvette Francino
    * grab date: 15-02-2017
    * post/revision date: February 2015

* **Some code used and modified from** 
 * http://programmerguru.com/android-tutorial/how-to-pick-image-from-gallery/ - on <em>3/10</em>
 * coderzheaven.com/2012/04/20/select-an-image-from-gallery-in-android-and-show-it-in-an-imageview/ - on <em>3/10</em>
 * developer.android.com/training/camera/photobasics.html - on <em>3/12</em>
 * https://www.youtube.com/watch?v=nOdSARCVYic - on <em>3/26</em>
 * http://stackoverflow.com/questions/27774414/add-bigger-margin-to-edittext-in-android-alertdialog - on <em>3/25<em>
 * http://www.mysamplecode.com/2012/11/android-spinner-set-selected-item-by-value.html - on <em>3/12<em>
 * http://stackoverflow.com/questions/30762861/how-to-handle-multiple-fragment-interaction-listeners-in-one-activity-properly - on <em>3/12<em>
 * http://stackoverflow.com/questions/9650798/hash-a-double-in-java - on <em>3/29<em>
 * http://www.android-examples.com/create-bar-chart-graph-using-mpandroidchart-library/ - on <em>4/2<em>
 * http://stackoverflow.com/questions/28020093/comparing-multiple-integers-in-if-statement-java#28020157 - on <em>4/1<em>
 * http://www.jsoneditoronline.org.
 * http://www.mkyong.com/java/java-how-to-overrides-equals-and-hashcode/ - on <em>3/3<em>
 * http://stackoverflow.com/questions/26139115/not-able-to-dynamically-set-the-setvisibility-parameter <em>3/13<em>



