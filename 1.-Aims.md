**I want to propose an approach that can be used when thinking about general Android app architecture.** 

This pattern described in this repo should have the following properties

- **Solves common Android pain points** -> Primarily, enabling you to structure your application to avoid the major troubles of working with asynchronous operations and properly decouple the State of your application from anything approaching a UI.

- **Fully Documented Approach** -> I want to be able to say to fellow devs "I have used approach X explained here" and they know exactly how the code works. Not just a "I have used an MV? approach" which understandably [means nothing to anybody](http://doridori.github.io/Android-Architecture-MV%3F/).

- **_Pattern_ over _Concept_** -> It falls closer to the pattern end of the spectrum than the concept end (i.e. steps to follow as opposed to abstract concepts). 

- **Jazzy Name** -> It should have a jazzy name which does not contain an **M**, **V** or **C**, even though it will essentially fall within the MVC family. Until I think of something better I will use the name **`Dynamo`** to refer to the stateful-Controller (_Controller_ is a term Im using _extremely_ broadly here) part of my approach. This is basically because its a cool sounding word and it seems like thats a pre-requisite for useful software concepts and open-source projects at present (when this trend becomes passé maybe I will rename something more descriptive like `StatefulController` or something thats currently counter-culture and boring like `GrayPotato™`)

- **Simple Design** -> It should have a clear separation of concerns.

- **No 3rd party code** -> In describing this approach I am going to primarily stay away from any 3rd party code, as I feel this may confuse the issue. Sometimes it is easy to jump to using a 3rd party solution to a problem without full consideration of the underlying issue. Also, this may help newcomers to the Android world that may already be feeling overwhelmed by the Android framework without introducing new frameworks / libraries on top. I will however mention some related libraries but only after introducing the problem it addresses and what a non-3rd party approach would look like. 
