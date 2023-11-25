#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection')

## IServiceLibrary Interface

A library where services that are registered through a [IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry') can be obtained from.

```csharp
public interface IServiceLibrary :
IdleOfTheAgesLib.DependencyInjection.IServiceRegistry
```

Implements [IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry')

| Methods | |
| :--- | :--- |
| [ContainsService(Type, string)](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService(System.Type,string).md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService(System.Type, string)') | Checks whether or not a service is registered with the given key. |
| [ContainsService&lt;TType&gt;(string)](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService_TType_(string).md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService<TType>(string)') | Checks whether or not a service is registered with the given key. |
| [Get(Type, string)](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type, string)') | Gets the instance for the requested [type](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).md#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).type 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type, string).type'). |
| [Get&lt;TType&gt;(string)](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get<TType>(string)') | Gets the instance for the requested [TType](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).md#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get<TType>(string).TType'). |
| [GetAllServiceNames()](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServiceNames().md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServiceNames()') | Obtains a list of the names of all registered services that can be obtained. |
| [GetInstances(IEnumerable&lt;ParameterInfo&gt;)](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetInstances(System.Collections.Generic.IEnumerable_System.Reflection.ParameterInfo_).md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetInstances(System.Collections.Generic.IEnumerable<System.Reflection.ParameterInfo>)') | Obtains instances for the provided [types](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetInstances(System.Collections.Generic.IEnumerable_System.Reflection.ParameterInfo_).md#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetInstances(System.Collections.Generic.IEnumerable_System.Reflection.ParameterInfo_).types 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetInstances(System.Collections.Generic.IEnumerable<System.Reflection.ParameterInfo>).types'), |
