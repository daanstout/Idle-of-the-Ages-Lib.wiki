#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary')

## ServiceLibrary\.Bind Method

| Overloads | |
| :--- | :--- |
| [Bind\(Type, string\)](ServiceLibrary.Bind#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)') | Obtains the [IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver') for the provided [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)\.type') and [key](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).key 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)\.key') combination\.   If no resolver exists, a new one will be created.  Note that if no resolver exists and [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)\.type') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving. |
| [Bind&lt;TType&gt;\(string\)](ServiceLibrary.Bind#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)') | Obtains the [IdleOfTheAgesLib\.DependencyInjection\.IResolver&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver-1 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\`1') for the provided [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.TType') and [key](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).key 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.key') combination\.   If no resolver exists, a new one will be created.  Note that if no resolver exists and [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.TType') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving. |

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string)'></a>

## ServiceLibrary\.Bind\(Type, string\) Method

Obtains the [IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver') for the provided [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)\.type') and [key](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).key 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)\.key') combination\.

If no resolver exists, a new one will be created.

Note that if no resolver exists and [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)\.type') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> Bind(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type to get the resolver for\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific dependency required\.

Implements [Bind\(Type, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iserviceregistry.bind#idleoftheageslib-dependencyinjection-iserviceregistry-bind(system-type-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type,System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
The [IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver') for the [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)\.type') and [key](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).key 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)\.key') combination\.

#### Exceptions

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')  
Thrown if [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind(System.Type,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\(System\.Type, string\)\.type') is null\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string)'></a>

## ServiceLibrary\.Bind\<TType\>\(string\) Method

Obtains the [IdleOfTheAgesLib\.DependencyInjection\.IResolver&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver-1 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\`1') for the provided [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.TType') and [key](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).key 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.key') combination\.

If no resolver exists, a new one will be created.

Note that if no resolver exists and [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.TType') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver<TType>> Bind<TType>(string? key=null)
    where TType : class;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType'></a>

`TType`

The type to get the resolver for\.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific dependency required\.

Implements [Bind&lt;TType&gt;\(string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iserviceregistry.bind--1#idleoftheageslib-dependencyinjection-iserviceregistry-bind--1(system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\`\`1\(System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.DependencyInjection\.IResolver&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver-1 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\`1')[TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.TType')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver-1 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
The [IdleOfTheAgesLib\.DependencyInjection\.IResolver&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver-1 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\`1') for the [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.TType') and [key](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).key 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.key') combination\.

#### Exceptions

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')  
Thrown if [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Bind_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Bind\<TType\>\(string\)\.TType') is null\.