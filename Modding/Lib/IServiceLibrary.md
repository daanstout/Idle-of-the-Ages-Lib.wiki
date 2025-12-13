#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection')

## IServiceLibrary Interface

A library where services that are registered through a [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry') can be obtained from\.

```csharp
public interface IServiceLibrary : IdleOfTheAgesLib.DependencyInjection.IServiceRegistry
```

Implements [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry')

| Methods | |
| :--- | :--- |
| [ContainsService\(Type, string\)](IServiceLibrary.ContainsService#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService(System.Type,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.ContainsService\(System\.Type, string\)') | Checks whether or not a service is registered with the given key\. |
| [ContainsService&lt;TType&gt;\(string\)](IServiceLibrary.ContainsService#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService_TType_(string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.ContainsService\<TType\>\(string\)') | Checks whether or not a service is registered with the given key\. |
| [Get\(Type, string\)](IServiceLibrary.Get#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\(System\.Type, string\)') | Gets the instance for the requested [type](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\(System\.Type, string\)\.type')\. |
| [Get&lt;TType&gt;\(string\)](IServiceLibrary.Get#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\<TType\>\(string\)') | Gets the instance for the requested [TType](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\<TType\>\(string\)\.TType')\. |
| [GetAllServiceNames\(\)](IServiceLibrary.GetAllServiceNames() 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.GetAllServiceNames\(\)') | Obtains a list of the names of all registered services that can be obtained\. |
| [GetAllServices\(Type\)](IServiceLibrary.GetAllServices#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices(System.Type) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.GetAllServices\(System\.Type\)') | Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\. |
| [GetAllServices&lt;TType&gt;\(\)](IServiceLibrary.GetAllServices#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices_TType_() 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.GetAllServices\<TType\>\(\)') | Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\. |
| [TryGet\(Type, object, string\)](IServiceLibrary.TryGet#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\(System\.Type, object, string\)') | Tries to get the instance for the requested [type](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\(System\.Type, object, string\)\.type')\. |
| [TryGet&lt;TType&gt;\(TType, string\)](IServiceLibrary.TryGet#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\<TType\>\(TType, string\)') | Tries to get the instance for the requested [TType](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\<TType\>\(TType, string\)\.TType')\. |
