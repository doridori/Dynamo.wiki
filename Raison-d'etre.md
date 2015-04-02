Most Android code-bases suffer from the same common pain points:

- Activities and Fragments sometimes end up doing everything in an app (lets call these `God-View`s), or just talking to the model directly. This results is messy, hard to read, hard to maintain, hard to debug and hard to test code. 

- God objects are bad in any case, but mix together Asynchronous code and the Android lifecycle and its like mixing slugs and salt. **Painful death awaits**. This is because `Activities`, `Fragments` and `Views` are all highly transient and you never know when your asynchronous call is going to want their attention.

- Device [Config-changes](http://developer.android.com/guide/topics/resources/runtime-changes.html) are going to happen, even if you do lock your app to portrait (please don't do this). Thus is life.

- Process death sometimes needs to be recovered from.

- Much of your day to day code is working with **_state_** based stuff (collecting data, loading data, showing data, changing data) 

- Different devices and screen sizes sometimes require different UIs for the same functionality or data set. 

- Some Views will have more than one instance on the screen at a time. 

We want to make all the above easy to work with with our proposed pattern.