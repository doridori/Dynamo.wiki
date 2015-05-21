I have spoken to a few about event-bus based patterns. I have played with this approach but in my mind this is best used for events and messaging only, rather than for holding controller states. 

It is very easy to lose control of things like scoping and multiple controllers for the same view type in this way. For this reason also memory management can be an issue.

A common issue is that it works well for routing calls and responses but there is not an obvious solution to hooking up to missed responses, say one which may have come back while your activity was temporarily-destroyed due to memory constraints. You could use sticky evernt but then you lose some control over the response lifecycle _and_ could only hold one sticky event for each call type in mem, whereas in practise you may have many components calling the same controller / api method at the same time.

If someone has found a good solution that addresses the _pain points_ at the [beginning of this wiki](https://github.com/doridori/Dynamo/wiki/2.-Raison-d'etre) I would love to see it.
