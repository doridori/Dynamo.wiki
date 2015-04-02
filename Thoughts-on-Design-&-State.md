## 1. View

A great starting point is to treat the `Activity` / `Fragment` / `View` classes as something that is **only** related to the **presentation** and **layout** of the UI. This is effectivly treating it only as the View component of the `MVC` family of design concepts. 

I feel like a lot of the blogs I have read state the `Activity` / `Fragment` to be the `Controller` part of MVC, which I feel leads to many software design issues related to the pain points listed above. 

_**Note on headless-UI classes**: Some patterns/approaches will abstract the `View`s properties and pull it into a seperate presentation state (headless-UI) class, which contains stuff like direct mappings to the ui components state (i.e. this button is enabled, this text field currently contains this text). I will be avoiding this apporach as then I would need to potentially mess around with two way data-binding (think MvvM) which will add extra complexity. I would consider going this route maybe if I wanted to use some X-platform solution and codify the UI requirements in the X-plattform codebase, else I dont see much point at present. Some argue its easier to test the UI as you can efftivly test the headless-UI, but then you would still need to test the mapping between the UI and headless-UI so again, I dont see much advantage here atm._

## 2. State-Based Controller (`Dynamo`)

The `Controller` component for a `Activity` / `Fragment` / `View` Component is the crux of this approach. This has the following requirements

1. It should not reference the View component in any way. In fact, it can be used without a View at all. 
    - Great for testing
    - Great for not leaking memory / `Views` 
    - Great for switching View implementations.
2. It should be **independent from the Android lifecycle** to the point where the View components config-changes do not touch the Controller.
    - So as to remove the hassle for thinking about asyncronous callbacks and config changes
3. It should be able to recreate itself after process death to some degree (or at least have the option to).
    - In practise this is sometimes required. Using the Android docs suggested app architecture of bundling everything (controller code) into an `Activity` this is handled in exactly the same way as config-changes i.e. via the `savedInstanceState` `Bundle`. With our new method config-changes will not require a savedState bundle, whereas process death may.
4. There needs to be some independant way to manage Controller lifecycle / scope / liveness.
    - This one may not be as immediatly obvious but due to that the Controller lifecycle is now somewhat seperated from the parent Views lifecycle we need to think about a uniform way of handling this. More later.
5. View components should be able to hook into the Controller at any point and work with the **current _state_** of the Controller.
    - As the View will be recreated on config-change the Controller may be in any of its predefined states. It makes sense to have a sensible approach to this scenario.

## 3. Model 

The Model part in all the traditional MVC approach is pretty much the same, and it will be the same here also. Just in case your wondering we will be using a model like Martin Fowlers [Domain Model](http://martinfowler.com/eaaCatalog/domainModel.html).

> An object model of the domain that incorporates both behavior and data.

# A Word on _State_

I find that most apps deal mostly in State. By this I mean many apps are about consuming some form of Web API. This may involve logging in, sending data, loading data, sorting data, and a host of other (usually asyncronous) operations. This can quickly result in messy code with many `if`s and conditionals, which also can quickly get out of sync with the parent `Activity` or `Fragment` if a config-change occurs in the middle of a state change.


If you build apps like this common states may be LOADING, LOADING_ERROR, LOADED. This can easily be represented in a **[state machine](http://en.wikipedia.org/wiki/Finite-state_machine)** and then the states **pushed** out to any observing View implementations. This example is trivial but the resulting code is pretty simple and easy to see whats going on, and on the occasion your state machine gets more involved its a really nice approach imho.

State-Machines can be very simple to very complicated. There are a librarys out there to help you construct state machine implementations from differnt definition files. I have created a really simple one however which lets you create you own `State` subclasses and pass them into the `StateMachine` when needed. See [StateMachine.java](https://github.com/doridori/AndroidUtils/blob/master/App/src/main/java/com/doridori/lib/model/patterns/StateMachine.java) for more, but I will show this in use later.

Initially this concept may seem to add a layer of complexity, but in practise its quite simple and the alternative would be to expose an interface to the View component. This however can get messy fast, as the Controller still needs to represent the state internally but would still need to then fit the detail of that state through an interface methods signiture. I see no advantage here, unless the Controller is stateless - which may mean we dont need a Controller at all.

There are two ways of interacting with a stateful controller (Dyanamo).

1. **View -> Dynamo**. Calling a method on a controller directly. This is generally used for user-triggerd operations like 'load data'. Behind the controller this may be:

    **A.** Delegated to the current `State` which implements a 'behaviour' `interface` which _all_ states for a controller implement (like how the `MediaPlayer` on Android works where `start()` can be called for all states but some will compain).

    **B.** May use some other method like `instanceOf` to check the current state before switching to another state. `instanceOf` is [usually frowned upon](http://www.javapractices.com/topic/TopicAction.do?Id=31) as a design smell as some see if as a failure of proper OOP, but [in some cases](http://stackoverflow.com/a/2790215/236743) it may work for you :)
2. **Dynamo -> View**. Via observed state changes and methods on the individual states. This is best for situations when the View component may want to query some information about the current state _as soon as it is made available to the View_. This interface is easily exposed via the `Visitor` pattern. More on this later.
