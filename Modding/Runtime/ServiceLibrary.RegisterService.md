#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary')

## ServiceLibrary\.RegisterService Method

| Overloads | |
| :--- | :--- |
| [RegisterService\(Type, Func&lt;IServiceLibrary,object&gt;, string\)](ServiceLibrary.RegisterService#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.RegisterService\(System\.Type, System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,object\>, string\)') | Registers a service to the library\. |
| [RegisterService\(Type, Type, string\)](ServiceLibrary.RegisterService#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.RegisterService\(System\.Type, System\.Type, string\)') | Registers a service to the library\. |
| [RegisterService\(Type, Type, Func&lt;IServiceLibrary,object&gt;, string\)](ServiceLibrary.RegisterService#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.RegisterService\(System\.Type, System\.Type, System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,object\>, string\)') | Registers a service to the library\. |
| [RegisterService&lt;TInterface,TImplementation&gt;\(string\)](ServiceLibrary.RegisterService#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.RegisterService\<TInterface,TImplementation\>\(string\)') | Registers a service to the library\. |
| [RegisterService&lt;TInterface,TImplementation&gt;\(Func&lt;IServiceLibrary,TInterface&gt;, string\)](ServiceLibrary.RegisterService#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.RegisterService\<TInterface,TImplementation\>\(System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,TInterface\>, string\)') | Registers a service to the library\. |
| [RegisterService&lt;TInterface&gt;\(Func&lt;IServiceLibrary,TInterface&gt;, string\)](ServiceLibrary.RegisterService#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.RegisterService\<TInterface\>\(System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,TInterface\>, string\)') | Registers a service to the library\. |

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string)'></a>

## ServiceLibrary\.RegisterService\(Type, Func\<IServiceLibrary,object\>, string\) Method

Registers a service to the library\.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService(System.Type interfaceType, System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object> factory, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).interfaceType'></a>

`interfaceType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the interface\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).factory'></a>

`factory` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

A factory that is used to create the instance\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

Implements [RegisterService\(Type, Func&lt;IServiceLibrary,object&gt;, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iserviceregistry.registerservice#idleoftheageslib-dependencyinjection-iserviceregistry-registerservice(system-type-system-func{idleoftheageslib-dependencyinjection-iservicelibrary-system-object}-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\(System\.Type,System\.Func\{IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,System\.Object\},System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,string)'></a>

## ServiceLibrary\.RegisterService\(Type, Type, string\) Method

Registers a service to the library\.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService(System.Type interfaceType, System.Type implementationType, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,string).interfaceType'></a>

`interfaceType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the interface\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,string).implementationType'></a>

`implementationType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the implementation\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

Implements [RegisterService\(Type, Type, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iserviceregistry.registerservice#idleoftheageslib-dependencyinjection-iserviceregistry-registerservice(system-type-system-type-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\(System\.Type,System\.Type,System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string)'></a>

## ServiceLibrary\.RegisterService\(Type, Type, Func\<IServiceLibrary,object\>, string\) Method

Registers a service to the library\.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService(System.Type interfaceType, System.Type? implementationType, System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object>? factory, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).interfaceType'></a>

`interfaceType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the interface\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).implementationType'></a>

`implementationType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the implementation\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).factory'></a>

`factory` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

A factory that is used to create the instance\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

Implements [RegisterService\(Type, Type, Func&lt;IServiceLibrary,object&gt;, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iserviceregistry.registerservice#idleoftheageslib-dependencyinjection-iserviceregistry-registerservice(system-type-system-type-system-func{idleoftheageslib-dependencyinjection-iservicelibrary-system-object}-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\(System\.Type,System\.Type,System\.Func\{IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,System\.Object\},System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(string)'></a>

## ServiceLibrary\.RegisterService\<TInterface,TImplementation\>\(string\) Method

Registers a service to the library\.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService<TInterface,TImplementation>(string? key=null)
    where TInterface : class
    where TImplementation : class;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(string).TInterface'></a>

`TInterface`

The type of the interface\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(string).TImplementation'></a>

`TImplementation`

The type of the implementation\.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

Implements [RegisterService&lt;TInterface,TImplementation&gt;\(string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iserviceregistry.registerservice--2#idleoftheageslib-dependencyinjection-iserviceregistry-registerservice--2(system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\`\`2\(System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string)'></a>

## ServiceLibrary\.RegisterService\<TInterface,TImplementation\>\(Func\<IServiceLibrary,TInterface\>, string\) Method

Registers a service to the library\.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService<TInterface,TImplementation>(System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface>? factory, string? key=null)
    where TInterface : class
    where TImplementation : class;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface'></a>

`TInterface`

The type of the interface\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TImplementation'></a>

`TImplementation`

The type of the implementation\.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).factory'></a>

`factory` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[TInterface](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.RegisterService\<TInterface,TImplementation\>\(System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,TInterface\>, string\)\.TInterface')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

A factory that is used to create the instance\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

Implements [RegisterService&lt;TInterface,TImplementation&gt;\(Func&lt;IServiceLibrary,TInterface&gt;, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iserviceregistry.registerservice--2#idleoftheageslib-dependencyinjection-iserviceregistry-registerservice--2(system-func{idleoftheageslib-dependencyinjection-iservicelibrary---0}-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\`\`2\(System\.Func\{IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,\`\`0\},System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string)'></a>

## ServiceLibrary\.RegisterService\<TInterface\>\(Func\<IServiceLibrary,TInterface\>, string\) Method

Registers a service to the library\.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService<TInterface>(System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface> factory, string? key=null)
    where TInterface : class;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface'></a>

`TInterface`

The type of the interface\.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).factory'></a>

`factory` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[TInterface](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.RegisterService\<TInterface\>\(System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,TInterface\>, string\)\.TInterface')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

A factory that is used to create the instance\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

Implements [RegisterService&lt;TInterface&gt;\(Func&lt;IServiceLibrary,TInterface&gt;, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iserviceregistry.registerservice--1#idleoftheageslib-dependencyinjection-iserviceregistry-registerservice--1(system-func{idleoftheageslib-dependencyinjection-iservicelibrary---0}-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\`\`1\(System\.Func\{IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,\`\`0\},System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.DependencyInjection\.IResolver](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iresolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.