In node.js you can use the evenEmitter package to start with the event driven programming.
const EventEmitter = require('events').EventEmitter;
const myEventEmitter = new EventEmitter;

after eventEmitter is in our app you can use the .emit method to trigger the desired event. Then to remove the listener you can simply use the removeListener method to take that event off.
 

You can write all the code for specific listener events and instead of writing the same code again you can just use the emit method and it will place your event wherever you need it.