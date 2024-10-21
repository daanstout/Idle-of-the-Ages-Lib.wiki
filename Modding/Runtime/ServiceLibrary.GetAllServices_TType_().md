#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary')

## ServiceLibrary.GetAllServices<TType>() Method

Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with.

```csharp
public System.Collections.Generic.IEnumerable<TType> GetAllServices<TType>();
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices_TType_().TType'></a>

`TType`

The type to search for.

Implements [GetAllServices&lt;TType&gt;()](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices--1 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices``1')

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TType](ServiceLibrary.GetAllServices_TType_()#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices_TType_().TType 'IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices<TType>().TType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A list of all interfaces for the provided type.