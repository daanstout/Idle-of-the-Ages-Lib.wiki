#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection').[IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry')

## IServiceRegistry\.RegisterService Method

| Overloads | |
| :--- | :--- |
| [RegisterService\(Type, Func&lt;IServiceLibrary,object&gt;, string\)](IServiceRegistry.RegisterService#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\(System\.Type, System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,object\>, string\)') | Registers a service to the library\. |
| [RegisterService\(Type, Type, string\)](IServiceRegistry.RegisterService#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\(System\.Type, System\.Type, string\)') | Registers a service to the library\. |
| [RegisterService\(Type, Type, Func&lt;IServiceLibrary,object&gt;, string\)](IServiceRegistry.RegisterService#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\(System\.Type, System\.Type, System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,object\>, string\)') | Registers a service to the library\. |
| [RegisterService&lt;TInterface,TImplementation&gt;\(string\)](IServiceRegistry.RegisterService#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\<TInterface,TImplementation\>\(string\)') | Registers a service to the library\. |
| [RegisterService&lt;TInterface,TImplementation&gt;\(Func&lt;IServiceLibrary,TInterface&gt;, string\)](IServiceRegistry.RegisterService#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\<TInterface,TImplementation\>\(System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,TInterface\>, string\)') | Registers a service to the library\. |
| [RegisterService&lt;TInterface&gt;\(Func&lt;IServiceLibrary,TInterface&gt;, string\)](IServiceRegistry.RegisterService#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\<TInterface\>\(System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,TInterface\>, string\)') | Registers a service to the library\. |

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string)'></a>

## IServiceRegistry\.RegisterService\(Type, Func\<IServiceLibrary,object\>, string\) Method

Registers a service to the library\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService(System.Type interfaceType, System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object> factory, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).interfaceType'></a>

`interfaceType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the interface\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).factory'></a>

`factory` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

A factory that is used to create the instance\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,string)'></a>

## IServiceRegistry\.RegisterService\(Type, Type, string\) Method

Registers a service to the library\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService(System.Type interfaceType, System.Type implementationType, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,string).interfaceType'></a>

`interfaceType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the interface\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,string).implementationType'></a>

`implementationType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the implementation\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string)'></a>

## IServiceRegistry\.RegisterService\(Type, Type, Func\<IServiceLibrary,object\>, string\) Method

Registers a service to the library\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService(System.Type interfaceType, System.Type implementationType, System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object>? factory, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).interfaceType'></a>

`interfaceType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the interface\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).implementationType'></a>

`implementationType` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type of the implementation\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).factory'></a>

`factory` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

A factory that is used to create the instance\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService(System.Type,System.Type,System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,object_,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(string)'></a>

## IServiceRegistry\.RegisterService\<TInterface,TImplementation\>\(string\) Method

Registers a service to the library\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService<TInterface,TImplementation>(string? key=null)
    where TInterface : class
    where TImplementation : class;
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(string).TInterface'></a>

`TInterface`

The type of the interface\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(string).TImplementation'></a>

`TImplementation`

The type of the implementation\.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string)'></a>

## IServiceRegistry\.RegisterService\<TInterface,TImplementation\>\(Func\<IServiceLibrary,TInterface\>, string\) Method

Registers a service to the library\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService<TInterface,TImplementation>(System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface>? factory, string? key=null)
    where TInterface : class
    where TImplementation : class;
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface'></a>

`TInterface`

The type of the interface\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TImplementation'></a>

`TImplementation`

The type of the implementation\.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).factory'></a>

`factory` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[TInterface](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\<TInterface,TImplementation\>\(System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,TInterface\>, string\)\.TInterface')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

A factory that is used to create the instance\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface,TImplementation_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string)'></a>

## IServiceRegistry\.RegisterService\<TInterface\>\(Func\<IServiceLibrary,TInterface\>, string\) Method

Registers a service to the library\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.DependencyInjection.IResolver> RegisterService<TInterface>(System.Func<IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface> factory, string? key=null)
    where TInterface : class;
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface'></a>

`TInterface`

The type of the interface\.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).factory'></a>

`factory` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[TInterface](IServiceRegistry#IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).TInterface 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\.RegisterService\<TInterface\>\(System\.Func\<IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary,TInterface\>, string\)\.TInterface')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

A factory that is used to create the instance\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.RegisterService_TInterface_(System.Func_IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,TInterface_,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to store the service under\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
If succesful, the resolver the service has been registered under, if not succesful, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.