#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.GetAllServices(Type) Method

Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with.

```csharp
public System.Collections.Generic.IEnumerable<object> GetAllServices(System.Type type);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices(System.Type).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type to search for.

Implements [GetAllServices(Type)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices#IdleOfTheAgesLib_DependencyInjection_IServiceLibrary_GetAllServices_System_Type_ 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices(System.Type)')

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A list of all interfaces for the provided type.