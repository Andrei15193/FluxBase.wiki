Handles the provided _actionData_.

This is a [protected](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/protected) [virtual](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/virtual) method.

```c#
protected virtual void Handle(ActionData actionData)
```

### Parameters
* __actionData__ [ActionData](https://github.com/Andrei15193/FluxBase/wiki/ActionData-Class)\
The [ActionData](https://github.com/Andrei15193/FluxBase/wiki/ActionData-Class) that was dispatched.

### Remarks
The default implementation maps all methods (public and private alike) that return [void](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/void)
and have one parameter that is an [ActionData](https://github.com/Andrei15193/FluxBase/wiki/ActionData-Class) or a subtype of [ActionData](https://github.com/Andrei15193/FluxBase/wiki/ActionData-Class)
and calls the method whose parameter is closest to the actual type of the provided _actionData_.

If a method where the actual type of the _actionData_ matches exactly then that method is called,
otherwise the method with the most sepcific base class (i.e.: the closest base type in the inheritance chain)
is called if one can be found.

The search includes methods defined in base [Store](https://github.com/Andrei15193/FluxBase/wiki/Store-Class)s even if they are private.

### See Also
* [FluxBase](https://github.com/Andrei15193/FluxBase/wiki)
* [Store](https://github.com/Andrei15193/FluxBase/wiki/Store-Class)