# Welcome to the MoodSwing Glossary!

***
## User Definitions
**MIGHT CHANGE LATER. Doesn't really make sense to have users, participants, and system admins, they all do the same thing.**
* **User** - A person who uses the app, identified by their username.
    * *Has* a unique username.

* **Participant** - An end user of the app. Someone who uses the general functions of the app.
    * *Can* Add a mood event to their mood history.
    * *Can* View a mood event.
    * *Is a* User.
* **Requesting Participant** - A participant who is requesting to follow a receiving participant.
    * *Is a* Participant.
* **Receiving Participant** - A participant who is receiving a follow request from a requesting participant.
    * *Is a* Participant.
* **Follower** - A participant who is following another participant. This other participant is usually specified when talked about. 
    * *Is a* Participant.

* **System Administrator** - Has specific size restrictions on photos (65536 bytes).
    * *Is a* User.


## App Word Definitions
* **Explanation** - Long text description of what caused the mood event.
    * Intended to be lengthy. Is the size of a paragraph.

* **Follow** - Choosing to receive updates from a given user.
    * Requesting participant must receive confirmation from receiving participant.

* **History** - A user's own mood history.
    * Allows a participant to view their past Moods.

* **Location** - The physical location that a Mood Event took place.
    * The current location of the participant when the Mood Event is created.

* **Mood** - Describes the mood of the participant during a Mood Event.
    * Chosen from a pre-determined list of moods.
    * Represented by an emoticon that matches the mood. (Angry, sad, disgusted, etc.)

* **Mood Event** - A unit of info that can be made by a participant that describes a particular instance of how the participant was feeling and why.
    * *Has* a Mood.
    * *Has* a date (the current date upon creation).
    * *Can Have* a Trigger.
    * *Can Have* an Explanation.
    * *Can Have* a Social Situation.
    * *Can Have* a Photograph.
    * *Can Have* a Location.

* **Mood History** - The mood events of the participant using the app.
    * *Has* the Mood Events of the participant using the app (can have nothing).

* **Photograph** - An image attached to a Mood Event.
    * Under 65536 bytes.

* **Social Situation** - The social situation of a Mood Event. 
    * The number of people around during the Mood Event.

* **Trigger** - Short text description of what triggered the mood event.
    * Maximum 20 characters in length.


## Wiki Word Definitions
* **App** - An app is a software application designed to run on mobile devices such as smartphones and tablet computers.

* **Use Case** - A list of actions/events defining the interactions between an actor and a system to achieve a goal.

* **User Story** - Captures a description of a software feature from a user-end perspective. The user story describes the type of user, what they want and why. A user story helps to create a simplified description of a requirement.

***
## To do:
* we are using language that says moods are added, not created.
* add mood feed with user's mood and other users' moods (described as mood following list in description)
* add license information
* review User Definitions. See note under heading.


***
## License Information:

***
## References:
* **"App" definition** - https://en.wikipedia.org/wiki/Mobile_app
    * grab date: 15-02-2017

* **"Use Case" definition** - https://en.wikipedia.org/wiki/Use_case
    * grab date: 15-02-2017

* **"User Story" definition** - http://searchsoftwarequality.techtarget.com/definition/user-story
    * author(s): Margaret Rouse, Yvette Francino
    * grab date: 15-02-2017
    * post/revision date: February 2015