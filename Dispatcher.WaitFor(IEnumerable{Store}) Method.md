Waits for the provided _store_ to complete.

This is a [public](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/public) method.

```c#
public void WaitFor(IEnumerable<Store> stores)
```

### Parameters
* __store__ [IEnumerable](https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1)\<[Store](https://github.com/Andrei15193/FluxBase/wiki/Store-Class)\>\
A collection of [Store](https://github.com/Andrei15193/FluxBase/wiki/Store-Class)s previously subscribed using the [Register(Store)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.Register(Store)-Method) method.

### Exceptions
* __[ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception)__ - Thrown when _stores_ is `null`.
* __[ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception)__ - Thrown when _stores_ contains `null` values.

### Remarks
The method only blocks for referred _stores_ that are registered and have not yet been executed.

### See Also
* [FluxBase](https://github.com/Andrei15193/FluxBase/wiki)
* [Dispatcher](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher-Class)