#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib.DependencyInjection').[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

## IServiceLibrary.GetAllServices<TType>() Method

Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with.

```csharp
System.Collections.Generic.IEnumerable<TType> GetAllServices<TType>();
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices_TType_().TType'></a>

`TType`

The type to search for.

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TType](IServiceLibrary.GetAllServices_TType_()#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices_TType_().TType 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices<TType>().TType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A list of all interfaces for the provided type.