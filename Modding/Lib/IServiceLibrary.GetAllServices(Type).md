#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib.DependencyInjection').[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

## IServiceLibrary.GetAllServices(Type) Method

Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with.

```csharp
System.Collections.Generic.IEnumerable<object> GetAllServices(System.Type type);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices(System.Type).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type to search for.

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A list of all interfaces for the provided type.