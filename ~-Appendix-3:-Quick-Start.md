Once you have an understanding of how Dynamo works this is a quick start list of design tasks. More detail for each is found in the rest of the Wiki.

1) Create a blank `Dynamo` extending class for the functionality you are implementing.

2) Think about what `State`s can be encountered for this.

3) List these states inside an inner Visitor interface like so.

```java
public interface Visitor
{
    public void onState(Started state);
    public void onState(Failed state);
    public void onState(Complete state);
}
```

4) Allow the `Dynamo` to be visited
```java
    public void visit(Visitor visitor)
    {
        getStateMachine().getCurrentState().accept(visitor);
    }
```
4) Create a base `State` interface like so

```java
//==================================================================//
// States
//==================================================================//

abstract class BaseState extends StateMachine.State
{
    public abstract void accept(Visitor visitor);
}
```

5) Create your base `State` skeletons

```java

    public class Started extends BaseState
    {

        @Override
        public void accept(Visitor visitor)
        {
            visitor.onState(this);
        }
    }
...
```

6) Your view should grab an instance of your `Dynamo` in a way that fits your app requirements (i.e. new(), injected, DynamoHolder, etc).

7) Implement `Observer` inside your view implementation *

```java
    @Override
    public void update(Observable observable, Object data)
    {
        myTaskDynamo.visit(this);
    }
```

8) Attach your `Observer` and get the current `State` (This example is using a `View` lifecycle method as opposed to an `Activity` or `Fragment`) *

```java
    @Override
    protected void onAttachedToWindow()
    {
        super.onAttachedToWindow();
        mExampleDynamo.addObserver(this);
        //get current state
        mExampleDynamo.visit(this);
    }
```
9) Make sure to detach your `Observers` in the corresponding lifecycle method! *

```java
    @Override
    protected void onDetachedFromWindow()
    {
        super.onDetachedFromWindow();
        mExampleDynamo.deleteObserver(this);
    }
```

10) Start your `Dynamo` (if its not already started itself inside constructor)

_* can move these into a `View` base class if desired and call the `Dynamo` methods on a passed in `Dynamo` instance_