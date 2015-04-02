##Common Android Pain Points

Most Android code-bases suffer from the same common pain points:

- Activities and Fragments sometimes end up doing everything in an app (lets call these `God-View`s), or just talking to the model directly. This results is messy, hard to read, hard to maintain, hard to debug and hard to test code. 

- God objects are bad in any case, but mix together Asynchronous code and the Android lifecycle and its like mixing slugs and salt. **Painful death awaits**. This is because `Activities`, `Fragments` and `Views` are all highly transient and you never know when your asynchronous call is going to want their attention.

- Device [Config-changes](http://developer.android.com/guide/topics/resources/runtime-changes.html) are going to happen, even if you do lock your app to portrait (please don't do this). Thus is life.

- Process death sometimes needs to be recovered from.

- Much of your day to day code is working with **_state_** based stuff (collecting data, loading data, showing data, changing data) 

- Different devices and screen sizes sometimes require different UIs for the same functionality or data set. 

- Some Views will have more than one instance on the screen at a time. 

We want to make all the above easy to work with with our proposed pattern.

##Existing Solutions

This is not to say that there are not well-architected approaches (blog posts or projects) out there, its just that I have not come across one which satisfies all 3 below requirements

1. Well & simply documented
2. Easy to jump into without being an Android 'guru'
3. Solves the above issues that arise from the `default` approaches. 

There are many blog posts at present which cover a subset of an MV* approach and I am also indebted to the authors for making the effort to document their approaches. IMHO I have not come across a single post or project for someone to link off to and say "this is exactly what we are doing". This is my attempt to start something for which I personally can do just that. A simple MV* style approach which is:

1) Relatively accessible for those newer to the Android world 
2) Lightweight and easy to understand
3) Explains how it solves common issues and provides examples for these cases