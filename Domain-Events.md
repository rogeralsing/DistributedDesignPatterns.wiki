# Domain Events

The dominant approach for this seems to be using domain events, where each service publish events regarding what have happened and other services can subscribe to those events. This seems to go hand in hand with the concept of smart endpoints, dumb pipes that is described by Martin Fowler here: http://martinfowler.com/articles/microservices.html#SmartEndpointsAndDumbPipes

![/domainevents.png](/domainevents.png)