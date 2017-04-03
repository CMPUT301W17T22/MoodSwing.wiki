This is a living document and will be updated as the project proceeds.

## Half-Way Prototype
The following use cases and functionalities should be completed for project part 4:
#### Feb 27 - Mar 6
* User login and account info storage. (Chris, Omer, Peter) (Completed)
* Construction of MVC structure. (Chris, Omer, Peter) (Completed)
* Implementation of location and picture in MoodEvent. (Fred, Peter) (Completed. Must allow permissions to use)

#### Mar 6 - Mar 13
* **Use Case 1** - Add Mood Event (Completed being able to add location)
    * considerations for offline synchronization will be handled in the final prototype
    * As of now Offline is being worked on
    * As of 2017/04/03, you can successfully add mood events while offline.
    * Offline functionality is partially working. When a participant loses connection and reconnects while logged in, changes are saved but when logging off the app and relogging in, changes are not saved. Offline is moved to a different branch to prevent breaking of master.
* **Use Case 2** - View a Mood Event (Completed)
* **Use Case 3** - Edit a Mood Event (Completed)
* **Use Case 4** - Delete a Mood Event (Completed)
* **Use Case 8** - View Mood History (Completed, able to view and click on events)
  

***

## Final Prototype ##
The following use cases and user stories should be completed for project part 5:
#### Mar 13 - Mar 20
* Complete UI testing for completed views
* Implement filtering for mood history (Nearly finished)
* Implementation of location and picture in Controller.
* **Use Case 5** - Ask to Follow a Participant (Brandon, Fred, Henry, Peter) (Complete)
* **Use Case 6** - Handle a Follow Request (Brandon, Fred, Henry, Peter) (Complete)
* **Use Case 9** - View Mood Map (Nearly done, requires elastic search to be fully complete)
    * Map fragment is implemented and fetches current user location on Mood Feed. 
    * Can view location of Mood Event when viewing Mood History on map fragment. 
    * As of 2017/04/03, mood map with markers is complete thus viewing mood map is complete.

#### Mar 20 - Mar 27
* Image size regulation/re-sizing (Completed)
* **Use Case 7** - View Mood Feed
    * including filtering options. 
    * As of Mar 30, filtering is nearly complete (needs to be implemented for maps)
    * Filtering is complete as of 2017/04/03

#### Mar 27 - April 3
* **"Wow" feature** - Update: Using statistics and demographics to demonstrate popularity of emotions.
    * API will likely need researching before project part 4 is reached.
    * As of April 2, 2017 Wow feature of statistics is completed. 
* ** Recent updates:
    * There is a small bug with followers and following UI that was unable to be resolved in time.