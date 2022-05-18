# Engine
The `IdleEngine` class is the central coordinator and manager of the framework. It keeps track of defined properties and handles the task of regularly updating them, support watching for different events.

The engine has a set of root properties.

## Supported data types
The engine supports the following data types:
* string (standard C# string)
* bool (standard C# bool)
* number (a custom BigDouble type, supporting arbitrary precision)
* dictionary (a string-keyed dictionary with value containers as values)
* null (standard C# null)

# Value Containers
Individual values are wrapped in a container which the engine uses to manage it.