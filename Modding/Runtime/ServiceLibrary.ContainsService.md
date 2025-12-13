#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary')

## ServiceLibrary\.ContainsService Method

| Overloads | |
| :--- | :--- |
| [ContainsService\(Type, string\)](ServiceLibrary.ContainsService#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService(System.Type,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.ContainsService\(System\.Type, string\)') | Checks whether or not a service is registered with the given key\. |
| [ContainsService&lt;TType&gt;\(string\)](ServiceLibrary.ContainsService#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService_TType_(string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.ContainsService\<TType\>\(string\)') | Checks whether or not a service is registered with the given key\. |

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService(System.Type,string)'></a>

## ServiceLibrary\.ContainsService\(Type, string\) Method

Checks whether or not a service is registered with the given key\.

```csharp
public bool ContainsService(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService(System.Type,string).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The service to check for\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService(System.Type,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to check with\.

Implements [ContainsService\(Type, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary.containsservice#idleoftheageslib-dependencyinjection-iservicelibrary-containsservice(system-type-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.ContainsService\(System\.Type,System\.String\)')

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the service exists, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService_TType_(string)'></a>

## ServiceLibrary\.ContainsService\<TType\>\(string\) Method

Checks whether or not a service is registered with the given key\.

```csharp
public bool ContainsService<TType>(string? key=null);
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService_TType_(string).TType'></a>

`TType`

The service to check for\.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.ContainsService_TType_(string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to check with\.

Implements [ContainsService&lt;TType&gt;\(string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary.containsservice--1#idleoftheageslib-dependencyinjection-iservicelibrary-containsservice--1(system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.ContainsService\`\`1\(System\.String\)')

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the service exists, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.