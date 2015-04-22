One of the benefits of using this decoupled approach is that it makes our core app operations easier to test. Automated testing is a real asset to our dev cycle, but a common issue we have as Android developers is that automating _UI_ testing has historically been quite painful. Common approaches people use are `Roboelectric`, `Robotium` and more recently `Espresso`, which are great additions to this area. 

While these are great and much-needed tools we can simplify matters somewhat by allowing the core functions of our app to be interacted with while bypassing the UI. Whereas the default architecture of the common `GodActivity` doesn't leave much scope for doing this and thus forcing many tests to be end-to-end and UI driven (as the code was pretty tightly coupled) now we can write test code against our `Dynamos` directly and bypass much of the UI driven aspect. UI testing still has a place (but a smaller one). This is true for the following cases:

1. Testing the binding between our UI and Dynamo - we can mock out our `dynamos` out here if needed and the tests become a lot simpler whereas before these would've really been more like integration tests touching more areas of our codebase.

2. Smoke tests - you may have a set of tests to work on your happy path through your whole application.

_Note: Also see the **Note on headless-UI classes** in the **View** section of [[3. Thoughts on Design & State]]_