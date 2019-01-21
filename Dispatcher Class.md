Represents a dispatcher, responsible for publishing messages to subscribers (stores). Follows the publish-subscribe pattern.

Base type: [object](https://docs.microsoft.com/dotnet/api/system.object).

This is a [public](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/public) class.

```c#
public class Dispatcher
```

### Constructors
* __[Dispatcher()](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher-Constructor)__ - Initializes a new instance of the [Dispatcher](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher-Class) class.

### Properties
* __[IsDispatching](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.IsDispatching-Property)__ - Indicates whether the dispatcher is currently dispatching a message.

### Methods
* __[Dispatch(ActionData)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.Dispatch(ActionData)-Method)__ - Publishes a message to all subscribed callbacks.
* __[Register(Action\<ActionData\>)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.Register(Action{ActionData})-Method)__ - Registers the provided callback for notifications. A callback may only be registered once.
* __[Register(Store)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.Register(Store)-Method)__ - Registers the provided store for notifications. A [Store](https://github.com/Andrei15193/FluxBase/wiki/Store-Class) may only be registered once.
* __[Unregister(object)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.Unregister(object)-Method)__ - Unregisters the callback with the provided id from notifications.
* __[Unregister(Store)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.Unregister(Store)-Method)__ - Unregisters the provided store from notifications.
* __[WaitFor(object)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.WaitFor(object)-Method)__ - Waits for the registered handler with the provided id to complete.
* __[WaitFor(IEnumerable\<object\>)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.WaitFor(IEnumerable{object})-Method)__ - Waits for the registered handlers with the provided ids to complete.
* __[WaitFor(object[])](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.WaitFor(object[])-Method)__ - Waits for the registered handlers with the provided ids to complete.
* __[WaitFor(Store)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.WaitFor(Store)-Method)__ - Waits for the provided store to complete.
* __[WaitFor(IEnumerable\<Store\>)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.WaitFor(IEnumerable{Store})-Method)__ - Waits for the provided stores to complete.
* __[WaitFor(Store[])](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.WaitFor(Store[])-Method)__ - Waits for the provided stores to complete.

# See Also
* [FluxBase](https://github.com/Andrei15193/FluxBase/wiki)