# Week 8


## Gangloff Maximilian 
This week, I added settings for the camera preview. This took me a bit more time than expected because I was not familiar with how the shared preferences worked and because I had to change the ComputePOIPoints class to make the settings work as I wanted to. We now can select between all the POIs, only the ones in the line of sight and the ones outside of the line of sight on the camera preview or in the settings.

Some of the feedback by the TAs were also addressed like the utility methods for the Camera Activity, the separation of the interfaces from the class files, a Storage and ImageHandler that handles the saving and retrieving of files, the separation of the HttpClient from the download task and some missing JavaDoc documentation.

The time estimates were quite good this week. One problem that I had is that I had to change a class. In the future, I should think more about how classes will be used later to try to make them as usable as possible right from the start instead of having to change them multiple times.

## Gabriel Bastien (Scrum Master)
I worked on caching the POIs this week. I implemented a class and methods that are called when the application needs the list of POI. If a caching file is available and if the user location corresponds to the bounding box cached in the file, the content of the file will be chosen and no new download will be performed. In the other case, the app would request the list of POI to the POI provider as usual. The file is saved under the cache folder of the applucation under JSON format. 
I implemented some tests for that a spent quite a lot of time testing because of failures that happened only when the whole test-suite was checked (and not when only the caching tests were performed). I finished my tasks on time this week.
Next week I will probably improve the caching to save even more data and implement some of the settings that are not bound the the application backend.


## Monea Giovanni
This week I designed once again the classes and abstractions for some of the main features I've implemented so far (auth services, database interaction, profile and user-related activities). Now, the activities (except for the rankings, as I had already more than doubled the 8 hours of work) are well decoupled from the DB interaction / auth service logic. 

In addition, I changed a lot even the Account / FirebaseAccount distinction, as now the former represents a local model, whereas the latter a remote one that extends the other.
Even if the changes took a lot of time (as I underestimated by a lot the time to adapt tests and solve unexpected problems), I'm quite satisfied with the results, as now the activities look way better without all the direct call to APIs.

What I've learned this week is that instead of directly writing code, I should spend more time thinking about useful abstractions that will make it easier to extend, change and, of course, use code.

Next weeks I will focus more on this.

## Olsson Alexander  
This week I only worked on creating a prototype for our new UI, that will be more modern than the first one using more icons and by taking a lot of inspiration from other applications that I use on a day to day basis. 
I estimated that this task would go quick (5H). My estimation was based on that what I though took a lot of time the last time was to learn how to use the tool Figma. Therefore it should go quicker this time, which it did. However since this is a more "advanced" UI with more though too it I still widely missestimated how long it took. I finished on about 16H.
I won't create any more prototypes so I am not sure what I can learn from this.
Under the report I have attached an pdf of how the prototypes every frame looks like. 

## Srinivasan Ravi 

This week I implemented the offline mode for the POIs. Through the settings the user is able to download the POIs by indicating a point on the map. The app will then save the offline mode preference and when new POIs are requested (on a location change) it will load the POIs from the file if it detects that the offline mode is active.

The POIs will be loaded in the POI list only if the user is at a distance below a fixed amount of meters from the point that was indicated before the download.

The UserPoint class now is observable, and the ComputePOIPoins observes the userPoint, meaning that when a change of location (there is a fixed threshold for minimum distance) is detected, the new POIs will be calculated.

Before starting to work on this I had to change the way the file was saved, as the JSONObject I was using before caused some problems. By creating a container and using Google gson library the issue was fixed, and testing went well.

## Group
This week we focused on implementing some backend functionnalities, like the downloading of the offline mode content and the caching of the POIs. We also took in consideration the major issue pointed out by the TA : the abstraction of the firebase database. I think we did great on both points, the database is now very well abstracted. 
We also worked on the design of the application which needed to be changed since all major features are now implemented. We discussed about well-structured prototype to see how the application should look like in the future.

