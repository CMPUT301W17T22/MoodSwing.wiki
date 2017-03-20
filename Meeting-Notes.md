This page is for meeting notes. If you meet with someone please enter here what you worked on or discussed, who was there, and also include the date.

Example of how it should be formatted: 

START EXAMPLE

## 2/19/2017. Chris, Fred, Brandon
Discussed sandwiches. Concluded that they are good.
* Are hotdogs sandwiches?
* Burgers are probably sandwiches, need to ask ken.

END EXAMPLE

# Meeting Notes

## 2/20/2017. Chris, Henry, Brandon, Peter.

Fred did a lot of work on the code base and unit testing.

Peter's .dia doesnt work. Chris and Henry will work on the UML diagrams on .dia, can meet together tomorrow.
Brandon and Peter will work on unit testing for now. Fred can join them when he returns from vacation and Omer can probably join Henry and Chris. 

We should make a unit testing branch. UML stuff can be done straight on master. Be careful when working on
the master branch. 

We can reconvene in two days once some work is done.

ElasticSearch?

Offline saving and loading tests. 

## 2/21/2017. Chris, Henry, Brandon, Peter.

Chris and Henry worked on solidifying most of the Model end of the UML diagram and adding comments. The Controller end of the UML diagram has been started, whereas the View end of the UML diagram has not been started.

Creation of Issues and Labels. Issues are specific tasks that are to be worked on, they have assigned workers, an open/close status, and labels. Labels are descriptors for the tasks. Each person in the group has a "workingon" label. When a group member is working on an Issue, they are to put their "workingon" label on the issue, so as to inform the rest of the group when they are working on something. This is intended to represent the actual time a person is working. If you are taking a break, or not actually in front of your computer working on the issue, remove your label.

Peter and Brandon planned and built unit tests for all of the model classes we have so far.

Discussed some functionality as a group. 

## 2/27/2017. Fred, Brandon, Omer, Peter, Chris, Henry.

Start of Project Part 4.

Discussion of what we did. Making sure everyone understands the UML and MVC structure.
Custom pins, would go MoodEvent.getPin(). On the map view you would see the mood events custom pin, that displays the emoticon.

Everyone needs to do code documentation (issue 11), test cases (issue 12), if a method you need for your issue overlaps with someone else please coordinate with them so we dont encounter merge problems. Chris and Henry please keep the UML updated. If something differs from the UML please place a note on the Object Oriented design issue about it.

For using separate APIs or libraries please put references to where they are from and their references in their primary Javadoc and onto the references page on the wiki.

We should group use cases together.

There might be an issue of differentiating widgets between activities, we should keep an eye on this.
Don't be afraid of having long variable names for widgets, the more specific the better.

We should make a dummy main activity that just go to specific activities so we can do things in the order we want first.

Chris: User login stuff. Is free this week. MVC backend.

Everyone else is pretty busy this week.

Omer will come in after Friday and help Chris on the user login stuff, Peter can help.

Priorities Chronological:

1. User Login 
2. Follower/Following
3. Add Mood Event
4. View Mood History
5. View Mood Event
6. Mood Feed
7. Mood Map

Make sure that while working on the same use case not to do the same thing. 

How do we store images onto ElasticSearch?

Next meeting in lab on Thursday. We will see where we are then and continue. TA feedback is mostly on release plan, which we have internally addressed.

Superclass follower/following list, to combine similar traits.

## 3/4/2017. Brandon, Chris, Henry (Peter might show up?).

Brandon + Henry are working on the MainActivity.

There will be a merge conflict between the Master and the MVCClasses branch when we merge. Fred changed the functionality of the following/follower list into one ApprovalList class. The implementation looks good but the changes were made to the old master branch, so the merge will conflict.

From now on, changes should be made to the MVCClasses branch or to a branch made from the MVCClasses branch.

Also, please make sure to add the Jest droid snapshot to your file dependencies. The snapshot is already in the src/include folder. To do this, in Android Studio, go to Project Structure -> App -> Dependencies -> + -> Add File Dependency -> Choose src/include/jest_droid_snapshot.jar. (The name is not jest_droid_snapshot, but the file is there and you get the idea.) Without doing this, the Jest stuff will not work.

Chris forgot that he doesn't have Android Studio on his laptop, and probably will go home to work.

Henry and Chris will probably meet up on Friday to update the UML and storyboard to the changes.

UPDATE: We ran into some issues with the tool bar not properly displaying what is wanted. Will do some more research/work
at home

## 3/6/2017. Fred, Brandon, Omer, Peter, Chris, Henry.

Tool bar still doesn't work. There is a toolbar widget you can use that's on there, but the current one used doesn't stick to the top. Brandon & co will keep on working on that and then try and get it so that you can navigate. 

Henry is pretty busy this week, but will be freer after Thursday. Omer will also be freer towards the end of this week. 

We should make our own index and then we can post to it for elasticsearch. Chris has made one and is trying to get it working. Other than that, the login stuff should basically be done. 

Master can be like the master production build. UAT branch is whatever we're working on that week. Unit Testing is done.  MVC branch was worked on by Brandon/Henry, but we will be finished working on it. 
<b>Work can now be done on UAT (or a new branch if needed). </b>

Follower/following have been combined into one class ApprovalList.

Login stuff is basically done, sidebar list still needs to be done, then we need add new mood event, view mood history, view mood feed, follower/following.
Peter doing add mood event, helping Henry with follower/following, Brandon does listview for mood feed and finish sidebar. 
We should have a day where we all get together and meet. Peter is free to meet up with people throughout the week to help. Omer is free for a few days.  

Plan to meet up on Saturday. If you want to meet up and work then just post in the chat. 

## 3/7/2017. Omer, Peter, Chris.

Okay so things got pretty messed up. We discovered an issue today that took the entire time to resolve. It had to do with the number of library dependencies, we had about 77. Because of the number of libraries, our app wouldnt build without requiring a memory override. To fix this, we changed the google play services library to just be the google play services maps library, as the general services library included too many smaller libraries. We are still probably pretty close to having too many libraries, so please be careful when adding new dependencies.

As well, going forward, please work off the folderfix branch. This branch has the fixed dependencies and fixed folders.

The only problem with folderfix is that iit is an entirely different structure from our previous project, so any past work will not merge properly. If you have work you've done on the older versions (before folderfix) we will need to manually put the changes into folderfix.


## 3/9/2017. Fred, Brandon, Peter, Chris, Henry.

This week, Chris did most (if not all) of the elasticsearch, Omer/Chris/Peter worked on fixing a library bug for a few hours, Henry/Brandon worked on the weekend, mainactivity as well as some tabs work and the toolbar, Fred fixed the backend for the follower/following stuff as well as implementing images and maps in the back end, Peter worked on Add Mood Event stuff.

TA Tips:
Remember to test sliding tab fragments. Keep Wow Features in mind. Problem with google maps is that there are many different versions and it is sometimes convoluted, but there is more support because many people use it. Know other options exist, one being OpenStreetMap. 



## 3/20/2017. Fred, Brandon, Peter, Chris, Henry.
Henry, Fred work on Google Maps until cutoff date Saturday.
Omer could get a head start on OSM maps in the case that Google Maps doesn't work.
Peter and Brandon work on photos.
Aim to meet up and work together on Sunday (the 26th) and meet up early for Thursday's lab.