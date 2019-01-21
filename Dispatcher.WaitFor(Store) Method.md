Waits for the provided _store_ to complete.

This is a [public](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/public) method.

```c#
public void WaitFor(Store store)
```

### Parameters
* __store__ [Store](https://github.com/Andrei15193/FluxBase/wiki/Store-Class)\
A [Store](https://github.com/Andrei15193/FluxBase/wiki/Store-Class) previously subscribed using the [Register(Store)](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher.Register(Store)-Method) method.

### Exceptions
* __[ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception)__ - Thrown when _store_ is `null`.

### Remarks
The method only blocks if the referred _store_ is registered and has not yet been executed.

### See Also
* [FluxBase](https://github.com/Andrei15193/FluxBase/wiki)
* [Dispatcher](https://github.com/Andrei15193/FluxBase/wiki/Dispatcher-Class)