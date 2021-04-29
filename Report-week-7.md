# Week 7


## Gangloff Maximilian 


## Gabriel Bastien
This week I worked on two tasks. The first one was the improvement of the Map activity and the OSMMap class I implemented last week. I added two buttons, one to zoom on the user location and one to toggle the map provider from default to satellite. The button have specially been designed to be transparent and round so that they don't disturb the user experience. 
In the second task I implemented the settings activity using android preferences. The activity is containing a few settings for now but will be improved in the future. The callback method for all buttons/switches/lists is already implemented but call empty methods for now. The language selection setting is already working (the language french has been added to the string resources).
I implemented the tests for these two tasks.
This week I underestimated a bit the time took for the settings activity (because of the testing part). 


## Monea Giovanni
This week I did not implement new features, as I had to improve tests using Firebase and Database connection.

In particular, I solved the problem that when multiple tests were running at the same time it could have happened that they had conflicted, as they used the same DB references and the same FB account. I solved this by enabling the anonymous FB users and by randomizing the IDs used on the DB in the tests.

Moreover, anonymous FB users made it possible to tests a few more methods of `ProfileActivity` that needed a logged FB account.

In addition, I moved the "Add friend" feature to a new Activity as, logically speaking, it was a separate Activity. This way `ProfileActivity` is also smaller and more compact. I also changed the logic to start an activity for results, as the old methods were deprecated.

I completed my tasks in the time I expected to, confirming I'm getting better at estimations. 

Next weeks I will try to improve the way I comment and document my code, as I think I'm not putting enough effort into it and I could do better.

## Olsson Alexander 
This week I worked on two tasks. Scaling fullscreen image to fit the fullscreen, and then later to be able to zoom the fullscreen. I was also supposed to solve a bug regarding that the Gallery is a bit jacked when scrolling, but there was not enough time. 
Both tasks took longer than expected, the fullscreen because it was a bit unclear on how we wanted it to look. Which lead to alot of unnecessary implementations. 
The zoom feature took a lot longer time because of testing. It was really hard to figure out how to test the feature. But I eventually got a few ideas of Giovanni and Ravi. 
It is hard to say what I will change until next time. I've said several times that I shouldn't underestimate how long tests take. Still I have also said to create smaller tasks instead of one big one. I feel like these two statements contradict each other since I only have 8 hours to distribute tasks on.  

## Srinivasan Ravi (Scrum Master)


## Group
