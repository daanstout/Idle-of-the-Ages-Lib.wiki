#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry')

## IServiceRegistry.Bind(Type, string) Method

Obtains the [IResolver](IdleOfTheAgesLib.DependencyInjection.IResolver.md 'IdleOfTheAgesLib.DependencyInjection.IResolver') for the provided [type](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type, string).type') and [key](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).key 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type, string).key') combination.  
  
If no resolver exists, a new one will be created.  
  
Note that if no resolver exists and [type](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type, string).type') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving!

```csharp
IdleOfTheAgesLib.DependencyInjection.IResolver Bind(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type to get the resolver for.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to the specific dependency required.

#### Returns
[IResolver](IdleOfTheAgesLib.DependencyInjection.IResolver.md 'IdleOfTheAgesLib.DependencyInjection.IResolver')  
The [IResolver](IdleOfTheAgesLib.DependencyInjection.IResolver.md 'IdleOfTheAgesLib.DependencyInjection.IResolver') for the [type](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type, string).type') and [key](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).key 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type, string).key') combination.

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown if [type](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).md#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type, string).type') is null.