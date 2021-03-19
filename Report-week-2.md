# Week 2

## Gangloff Maximilian
Fixed the issue in build.gradle file to make the cirrus CI working. Reimplemented camera-preview with documentation and tried to make the tests working for the cirrus CI.

I have not been able to work on my tasks this week because of the problems with Cirrus CI and the tests took way longer than expected. The tasks from this week will be moved to the tasks for next week.

## Gabriel Bastien
### Improve POI API handler
Total change on class structure structure. The class now extends the AsyncTask and runs in background.
The provider used also changed. Now only the POI that match the requirement `natural = peak` are returned by the API. The filtering method has been removed.
Done a lot of testing on that.

### Ranking 
Nothing implemented yet. Just thought about how the points are going to be given to the users

## Monea Giovanni

I implemented the Firebase Realtime Database and a Database class, used as an interface for our interactions with the database.

It took just a little more than expected to complete my task. The Database class still needs to be extended but already has some practical methods. I added some tests for the code I wrote last week and I also made some for the new class I created.

Next time, I will try to improve my code coverage.
 
## Olsson Alexander

My plan for this week was to connect the UI we had with the functions created last week. However since our CI did not work last week there where quite a lot of issues to fix it this week. Therefore my week consisted of trying to fix the CI, and then refactor a bunch of tests I did last week to get 100% code coverage. 
What I can take with me from this week is probably that it is easier to solve problems directly instead of postponing to solve them later.

## Srinivasan Ravi (Scrum master)

My plan for this week was to complete the work I did last week with documentation and tests and then to work on the 3dMap around the user. I wrote all of the documentation and reformatted the code to lower the cognitive complexity of the GPSTracker. I then got stuck in the process of testing the GPStracker class. I was not able to find any way to test the location of the user, despite multiple attempts.

Due to this reason, I was not able to start working on the 3dMap.

## Group
At the end of last week we were able to setup Cirrus CI correctly.

The demo has not changed for this week. The main focus was to reformat the work of last week and write the tests and the documentation. Tests regarding APIs have proved to be very hard to write. 

We have decided to postpone what we considering doing this week to the upcoming week to focus on getting the coverage up.