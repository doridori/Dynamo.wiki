 This post outlines a solution I have been using for app development. The idea is that it may spark new trains of thought for you, venerable reader, or alternativly allow you to see the error of _my_ ways and point me in the right direction. Either way, its win win for me :)

**I want to propose an approach that can be used when thinking about general Android app architecture.** 

This pattern described in this post should have the following properties

- It falls closer to the pattern end of the spectrum than the concept end (i.e. steps to follow as opposed to abstract concepts). 
- It should have a jazzy name which does not contain an **M**, **V** or **C**, even though it will essentually fall within the MVC family. Until I think of something better I will use the name **`Dynamo`** to refer to the stateful-Controller part of my approach. This is basically because its a cool sounding word and it seems like thats a pre-requisite for useful software concepts and open-source projects at present (when this trend becomes passé maybe I will rename something more descriptive like `StatefulController` or something thats currently counter-culture and boring like `GrayPotato™`)
- I want to be able to say to fellow devs "I have used approach X explained here" and they know exactly how the code works.
- It should have a clear seperation of concerns.

and lastly

- In describing this approach I am going to stay away from any 3rd party code, as I feel this may confuse the issue. Sometimes it is easy to jump to using a 3rd party solution to a problem without full consideration of the underlying issue. Also, this may help newcomers to the Android world that may already be feeling overwhealmed by the Android framework without introducing new frameworks / librarys on top. I will however mention some related libraries at the end of this post, some of which can be used to achieve the parts of the approach outlined here.
