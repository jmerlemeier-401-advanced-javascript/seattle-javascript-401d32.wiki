### Node.js event emitter explained
[link](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a)

* Event Emitter Class
  - Contain objects who emit events
  - eventEmitter.on() function: 

```
const EventEmitter = require('events');
class MyEmitter extends EventEmitter {}
const myEmitter = new MyEmitter();
myEmitter.on('event', function(a, b) {
  console.log(a, b, this);
  // Prints:
  //   Technoetics Club MyEmitter {
  //     domain: null,
  //     _events: { event: [Function] },
  //     _eventsCount: 1,
  //     _maxListeners: undefined }
});
myEmitter.emit('event','Technoetics', 'Club');
```

***

### Event-Driven Programming in Node.js
[link](https://alligator.io/nodejs/event-driven-programming/)

* Event Handler: callback function, called when an event is triggered.
* Main Loop: listens for event triggers and calls the associated event handler for that event.

#### eventEmitter is a **class** in Node.js 
1. We access the EventEmitter class through the **events module**: `const EventEmitter = require('events').EventEmitter;`
2. Once imported we’ll need to **create a new object** from the class to start using it: `const myEventEmitter = new EventEmitter;`
3. Write a function that will act as our **event listener**.
4. Use **EventEmitters** on method to set the listener.

```
const EventEmitter = require('events').EventEmitter;
const chatRoomEvents = new EventEmitter;

function userJoined(username){
  // Assuming we already have a function to alert all users.
  alertAllUsers('User ' + username + ' has joined the chat.');
}

// Run the userJoined function when a 'userJoined' event is triggered.
chatRoomEvents.on('userJoined', userJoined);
```
5.  EventEmitter has an **emit method** that we use to trigger the event. We would want to trigger this event from within a login function inside of our chatroom module.
```
function login(username){
  chatRoomEvents.emit('userJoined', username);
}
```
6. To **remove** event listeners in EventEmitter we can use the _removeListener_ or _removeAllListeners_ method

***

### EvenntEmitter in Node.js
[link](https://nodejs.org/api/events.html#events_class_eventemitter)

```
const myEmitter = new MyEmitter();
// Only do this once so we don't loop forever
myEmitter.once('newListener', (event, listener) => {
  if (event === 'event') {
    // Insert a new listener in front
    myEmitter.on('event', () => {
      console.log('B');
    });
  }
});
myEmitter.on('event', () => {
  console.log('A');
});
myEmitter.emit('event');
// Prints:
//   B
//   A
```
