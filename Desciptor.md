Composable descriptor (or just descriptor) is a meta data object which contains the information necessary to create an object instance.

A descriptor contains:

* methods — A set of methods that will be added to the object’s delegate prototype.
* properties — A set of properties that will be added to new object instances by assignment.
* initializers — An array of functions that will run in sequence. Stamp details and arguments get passed to initializers.
* staticProperties — A set of static properties that will be copied by assignment to the stamp.