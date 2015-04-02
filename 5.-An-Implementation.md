

#Dynamo Pattern: An Implementation

The example throughout will be for a simple app that performs a long running calculation, which sometimes randomly fails. This is pretty similar to generic network IO. I will start by outlining the main classes in this example and then will talk about some common scenarios below. There are two types of classes

1. Library class - Reusable generic classes
2. Project class - You will need to implement your own versions of these classes in your projects. These examples should serve as a simple guide

I will present these in an order that makes sense for an introduction.

##`ComputationActivity` (proj)

For this example we use an `Activity` but this could be a `Fragment` or `View` instance.

Check out the `onState()` methods inside the `Activity`. This allows a clean way of reacting to Dynamo state changes, and anyone new to the code base can see exactly whats going on. This is the home of all UI manipulation.

<div data-gist-id="1d0fb22ef6c4edee8d3c" data-gist-file="ComputationActivity_state.java">ComputationActivity.java State example</div>

Here is how a View instance (in this case an `Activity`) hooks up to a Dynamo instance. Note how a **fixed** name is passed to the `getDynamoController()` method. There are a few strategys here which are **key** to how you will reconnect with the exising Dynamo on config change. See the [DynamoHolder](https://github.com/doridori/Dynamo/blob/master/app/src/main/java/com/doridori/dynamo/DynamoHolder.java) javadoc for more info on the approaches here.

<div data-gist-id="1d0fb22ef6c4edee8d3c" data-gist-file="ComputationActivity_DynamoHookUp.java">ComputationActivity.java Dynamo hook up example</div>

Here is how we start the long running operation - in this case a computation.

<div data-gist-id="1d0fb22ef6c4edee8d3c" data-gist-file="ComputationActivity_start.java">
ComputationActivity.java start operation example</div>


##`StateMachine` (lib)

A useful class that will keep track of the current `State` for you.

Note the `State` class has abstract `enter()` and `exit()` methods which are called by the `StateMachine` and also optionally can

1. Share a base interface for methods that all states should implement.
2. Expose their own state-based interface. The state based interface is so the View implementation can query specific info that relates to this state only i.e. you may have a `getLoadedData()` method.


##`Dynamo` (lib)

A lightweight class that contains the `StateMachine` handling code.


##`DynamoHolder` (lib)

A class that handles holding on to n Dynamo instances. You can configure the size of the `DynamoHolder` for each Dynamo class type. Used in your project by the `DynamoManager` class.


##`ComputationDynamo` (proj)

Implmentor of `Dynamo`. The engine of the operation. There are a few things to note here.

1. The `StateMachine` which holds the current `State`
2. It extends `Observable`
3. It defines all possible `States` for the screens use-cases.
4. it exposes a `public` `*Visitor` interface which adheres to the `Visitor` pattern. This is to enable individual `States` to expose their own interfaces to consumers.

The minimal setup for this class is a little larger than without the above points, but I find it scales well and the more your `Dynamo` does the greater the benefit of this approach.


##`DynamoManager` (proj)

You will need one of these per project. It is a singleton than handles the `Dynamo` instances on a class by class basis. For each `Dynamo` you need to do two things

1) Create a Dynamo Holder

<div data-gist-id="1d0fb22ef6c4edee8d3c" data-gist-file="DynamoManager_dec.java">
Declaration example</div>

2) Create a getter for that `Dynamo` type with a passed in factory method (to enable Dynamo contructor data to be passed if needed)

<div data-gist-id="1d0fb22ef6c4edee8d3c" data-gist-file="DynamoManager_factory.java">
Factory example</div>
