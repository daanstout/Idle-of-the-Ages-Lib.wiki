#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib.DependencyInjection')

## IServiceLibrary Interface

A library where services that are registered through a [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry') can be obtained from.

```csharp
public interface IServiceLibrary :
IdleOfTheAgesLib.DependencyInjection.IServiceRegistry
```

Implements [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry')

| Methods | |
| :--- | :--- |
| [ContainsService(Type, string)](IServiceLibrary.ContainsService(Type,string) 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService(System.Type, string)') | Checks whether or not a service is registered with the given key. |
| [ContainsService&lt;TType&gt;(string)](IServiceLibrary.ContainsService_TType_(string) 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService<TType>(string)') | Checks whether or not a service is registered with the given key. |
| [Get(Type, string)](IServiceLibrary.Get(Type,string) 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type, string)') | Gets the instance for the requested [type](IServiceLibrary.Get(Type,string)#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).type 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type, string).type'). |
| [Get&lt;TType&gt;(string)](IServiceLibrary.Get_TType_(string) 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get<TType>(string)') | Gets the instance for the requested [TType](IServiceLibrary.Get_TType_(string)#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get<TType>(string).TType'). |
| [GetAllServiceNames()](IServiceLibrary.GetAllServiceNames() 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServiceNames()') | Obtains a list of the names of all registered services that can be obtained. |
