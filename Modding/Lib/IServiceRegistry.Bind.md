#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection').[IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry')

## IServiceRegistry\.Bind Method

| Overloads | |
| :--- | :--- |
| [Bind\(Type, string\)](IServiceRegistry.Bind#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)') | Obtains the [IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver') for the provided [type](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)\.type') and [key](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).key 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)\.key') combination\.   If no resolver exists, a new one will be created.  Note that if no resolver exists and [type](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)\.type') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving. |
| [Bind&lt;TType&gt;\(string\)](IServiceRegistry.Bind#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)') | Obtains the [IResolver&lt;TType&gt;](IResolver_TType_ 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\<TType\>') for the provided [TType](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.TType') and [key](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).key 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.key') combination\.   If no resolver exists, a new one will be created.  Note that if no resolver exists and [TType](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.TType') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving. |

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string)'></a>

## IServiceRegistry\.Bind\(Type, string\) Method

Obtains the [IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver') for the provided [type](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)\.type') and [key](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).key 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)\.key') combination\.

If no resolver exists, a new one will be created.

Note that if no resolver exists and [type](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)\.type') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> Bind(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type to get the resolver for\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific dependency required\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The [IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver') for the [type](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)\.type') and [key](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).key 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)\.key') combination\.

#### Exceptions

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')  
Thrown if [type](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind(System.Type,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\(System\.Type, string\)\.type') is null\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string)'></a>

## IServiceRegistry\.Bind\<TType\>\(string\) Method

Obtains the [IResolver&lt;TType&gt;](IResolver_TType_ 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\<TType\>') for the provided [TType](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.TType') and [key](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).key 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.key') combination\.

If no resolver exists, a new one will be created.

Note that if no resolver exists and [TType](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.TType') is either an interface or an abstract class, a factory should be provided as otherwise the resolver will throw an error when resolving.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver<TType>> Bind<TType>(string? key=null)
    where TType : class;
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType'></a>

`TType`

The type to get the resolver for\.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific dependency required\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IdleOfTheAgesLib\.DependencyInjection\.IResolver&lt;](IResolver_TType_ 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\<TType\>')[TType](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.TType')[&gt;](IResolver_TType_ 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\<TType\>')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The [IResolver&lt;TType&gt;](IResolver_TType_ 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\<TType\>') for the [TType](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.TType') and [key](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).key 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.key') combination\.

#### Exceptions

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')  
Thrown if [TType](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.Bind_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.Bind\<TType\>\(string\)\.TType') is null\.