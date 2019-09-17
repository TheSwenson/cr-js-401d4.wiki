methods — A set of methods that will be added to the object’s delegate prototype.
properties — A set of properties that will be added to new object instances by assignment.
initializers — An array of functions that will run in sequence. Stamp details and arguments get passed to initializers.
staticProperties — A set of static properties that will be copied by assignment to the stamp.
** Stamps**
`compose(…composables: […Composable]) => Stamp` takes any number of composables and returns a new stamp.
`init(…functions: […Function]) => Stamp` takes any number of initializer functions and returns a new stamp.
The stamp community has grown a lot recently. We’ve created a number of stamp-based libraries and utilities. The most used ones are Stampit (the original), react-stamp, and stamp-utils.