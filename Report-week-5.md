# Week 5

## Gangloff Maximilian
I was able to finish my two tasks this week. However, I was again way over my estimated time. I added the functionality to take a picture of the camera preview. While doing this task, I made the changes to convert the CameraPreview class into a Fragment. This took more time than expected because I encountered way more problems than expected. This showed me the importance of reflecting on how something should be implemented before starting to implement it. 

After that, I implemented the functionality to display the mountains represented by markers on the camera preview. For this, I implemented a helper class that gets the POIs around the user using the GeonamesHandler and then calculates the horizontal and vertical bearing of a start point and an endpoint. 

I spent more time this week on the project which allowed me to finish both of my tasks. I will need to separate the tasks in the future into multiple smaller tasks or increase their expected time.

## Gabriel Bastien
Added a single synchronize callback method to synchronize the data between the database and the app. I added a new section in the user profile in the database to save all peaks that have been discovered by the user so far. I added getter and setter and also a local hashtable (hashset) to save this data locally in the app as well. This is used to avoid to many read to the database. 
I also added an init activity to initialize all needed datastructure at app startup (load profile, pre-load surroundings Peaks POI etc...). This activity calls the database synchronize method on startup.

I also added tests for the above listed features/changes   

## Monea Giovanni
This week I implemented the "friends" system for our app. For now, I added the "add friend" feature that connects to the database, creates a list of friends on the app and keeps it synchronized with the DB. We chose to implement an "Instagram-like" friends system, meaning you can add a friend but the other person still doesn't have you as a friend unless you are added as well.

This friends system can still be improved by implementing a new activity to show the user's friends and their stats as well, but I already paved the way for this task by adding the friends' list on the Account class.

In addition, this week we did not have problems with the DB-involving tests, meaning that all the problems from the previous week are finally solved. 

I spent, as usual, more time than I expected but it was fine as last week we had the Easter break. Over the next weeks, I will try to split my tasks into smaller ones if possible so I can try to make more accurate estimations.

## Olsson Alexander (Scrum master)
This week I implemented a gallery.As I expected there were a bunch of tutorials regarding on how to do it which made it pretty straight forward. However I had some issues with the tests. More precisely there were issues with the bottom of the gallery, the toolbar creates problems which took some time to finish. 
For the first time I actually estimated the work time correctly. I did that by basically expecting that implementing the test and actual feature takes the same amount of time and not forgetting the time to rework after reviews. 
This week I also were the Scrum Master. It was fun, but I am not super satisfied with the work I did. I feel like I didn't have full control of the situation. I forgot to remind about meetings and so on. For next time I will spend some time in the beginning of the week to sit down and schedule all that needs to be done as a Scrum master.  

## Srinivasan Ravi

For this sprint, I implemented a LineOfSight class that allows the app to know which peaks are in line of sight (there is nothing blocking the sight) from the user's location. The class contains two public methods: the first one takes as an input a list of POIs and filters out the ones that are not visible from the user's location, the second one takes as an input a list of POIs and returns a map with the POIs labeled with a boolean value, indicating if the POI is visible from the user's location. 

To do this I'm plotting a line on the elevation map grid using Bresenham's algorithm and checking if the line that connects the user's location to the POI goes below the elevation of the line drawn by Bresenham's algorithm. If it does, it means that something is blocking the sight of that POI. To take advantage of parallelism the filtering/labeling and checking if the point goes below the above-mentioned line are done using parallel streams.

This sprint went very smoothly. I was able to complete my task in approximately 8 hours and I had no big troubles with the testing. I will try to work some more after my midterm to think about how and if to implement the async download of the elevation map.

## Group
This week was special since it was the Easter break. However the team did great! Everybody worked over the holiday and were done with their tasks before the actual week started. 

We still have issues with Cirrus that test are failing here and there. But we think we know why. That when tests run at the same time the database gets some wrong results. 

Our code coverage is still great, which is nice. 