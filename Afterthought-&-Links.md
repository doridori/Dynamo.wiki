
#Conclusion

I have seen a few people talking about this stuff recently, which prompted me to write my approach down also. I do feel like none of the MVP approaches I have seen address all these issues apart from Squares `Flow` & `Morter`, which I have not actually used as yet. As you probably know Square produce extremely high quality librarys and I imagine their solution is far superior to my own. I do however feel there is a benifit to understanding the issues which drive the creation of 3rd party approaches to all the above as it helps to further understanding of the platform and also gives insight in how to assess any furure potential solutions to this problem. Also, some projects do not allow the includsion of 3rd party code (rightly or wrongly) so hopefully if you didnt already nnow you may know what questions need asking when approaching your own architectural approach.

#Down the rabbit hole / related reading


- [Introduction to Model-View-Presenter on Android](http://konmik.github.io/introduction-to-model-view-presenter-on-android.html)

    Outlines the Nucleus library approach. This is pretty similar to what I have been working on, apart from it uses RxJava. RxJava is fantastic but it did not satifsy my requirement for staying away from 3rd party librarys so I have left out of this post. Its intesting as it uses an annotation for attaching the presenter which I will also look into. It has also tied together the Presenter state with the Views state restoration, something which I have not done explicitly and have instead added examples to the projects Wiki.

- [Android MVP - An Alternate Approach](http://blog.cainwong.com/android-mvp-an-alternate-approach/)
- [MVP for Android: how to organize the presentation layer](http://antonioleiva.com/mvp-android/)
- [Tired of conditionals? State pattern could help](http://bits.citrusbyte.com/state-design-pattern-with-ruby/?utm_source=rubyweekly&utm_medium=email)
