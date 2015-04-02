# What are the pain points of Android Developement?

- Activities and Fragments sometimes end up doing everything in an app, or just talking to the model directly. This results is messy, hard to read, hard to maintain, hard to debug and hard to test code.

- Asyncronous code and the Android lifecycle go together like slugs and salt. Painful death awaits. This is because `Ativities`, `Fragments` and `Views` are all highly transient.

- Config changes are going to happen, even if you do lock your app to portrait. Thus is life.

- Process death sometimes needs to be recovered from.

- Much of your day to day code is working with **_state_** based stuff (collecting data, loading data, showing data, changing data) 

- Different devices and screen sizes sometimes require differnt UIs for the same functionality or data set.

We want to make all the above easy to work with with our proposed pattern.