This library uses an opinionated way how it addresses infrastructure concerns. The assumptions are the following:

* It assumes the endpoint queue (queue which the dequeue strategy is bound to) exists and crashes hard if it doesn't
* It assumes that topics which you want to publish to exists and crashes hard if they don't
* It assumes that topics which an endpoint is subscribed to exists and have a proper queue forwarding on the endpoint subscription to the endpoints queue
* It assumes that queue, topic, subscription and forwarding configuration (so everything already described above) is setup manually on the broker

We took these restrictions in order to speed up the implementation of the library but also to reduce the amount of infrastructure magic that needs to be done inside the library. 

Furthermore we decided to address the broker infrastructure setup as part of a DevOps (deployment) process separated out from the library.