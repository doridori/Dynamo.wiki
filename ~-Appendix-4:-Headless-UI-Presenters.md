#What do I mean by a headless UI Presenter?

As discussed [elsewhere](http://doridori.github.io/Android-Architecture-MV%3F/) MVP is an ambiguous term, some of which propose a style of Presenter that holds all direct View properties and delegate methods for View interactions. Think a Views visibility state or a View.onClick() method.

#I don`t like it!

I do not like this approach for the reasons outlines below. I prefer that the Presenter / Controller / Dynamo / whatever instead is State based and allows the view classes to work out how to show themselves based upon that state and what intention is meant by user interaction with a View (so trivially the Dynamo would have a `.loadMoreData()` method as opposed to a `loadMoreDataButtonPressed()`). This frees the view classes to implement the UI however it wants while the middle layer is only concerned with the State of the application.

#"But its easier for testing!"

##...with View properties

Some patterns/approaches will abstract the `View`s properties and pull it into a separate presentation state (headless-UI) class, which contains stuff like direct mappings to the ui components state (i.e. this button is enabled, this text field currently contains this text). I will be avoiding this approach as then I would need to potentially mess around with two way data-binding (think MvvM) which will add extra complexity. I would consider going this route maybe if I wanted to use some X-platform solution and codify the UI requirements in the X-platform codebase, else I don't see much point at present. Some argue its easier to test the UI as you can effectively test the headless-UI, but then you would still need to test the mapping between the UI and headless-UI so again, I don't see much advantage here atm. 

##...by delegating View interactions

Similarly, delegating widget interactions to a Presenter is used in some flavours of proposed Android MVP solutions  with methods replicating the exact views actions (as well as properties mentioned in the above paragraph). For example `MyPresenter.someButtonIsPressed()`, with the idea that it reduces testing as you don`t have to spin up an android View hierarchy as you can instrument the Presenter class directly. To me this seems a bit of a red herring as I find the two interesting things to test are:

1. The stuff that happens after the view press, such as a network load, which can be tested without using this Presenter approach i.e. clicking on a button causes something to load - that something can already be tested without delegating the widget interaction to your Presenter.

2. That view controls are actually visible and interacting with them causing the correct view transitions to take place on screen. This also needs to be tested, regardless of if you have delegated the widget interactions, as this is a common point of test fail in development and between OS/OEM combos.

These two things have to be tested, adding an extra layer of delegation does not make testing easier to be but instead adds an extra layer of integration tests and results in a bigger Presenter - neither of which I desire!

outside of the interesting stuff that happens behind those user actions, which can be tested anyway,  I feel it can easily introduce an extra layer of testing instead.

#Conclusion

I think its fine to allow your view implementation to keep its direct View properties and interaction logic to itself as separating this does not make meaningful testing easier IMHO!