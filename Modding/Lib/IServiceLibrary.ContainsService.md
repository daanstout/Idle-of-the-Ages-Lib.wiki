#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection').[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')

## IServiceLibrary\.ContainsService Method

| Overloads | |
| :--- | :--- |
| [ContainsService\(Type, string\)](IServiceLibrary.ContainsService#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService(System.Type,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.ContainsService\(System\.Type, string\)') | Checks whether or not a service is registered with the given key\. |
| [ContainsService&lt;TType&gt;\(string\)](IServiceLibrary.ContainsService#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService_TType_(string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.ContainsService\<TType\>\(string\)') | Checks whether or not a service is registered with the given key\. |

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService(System.Type,string)'></a>

## IServiceLibrary\.ContainsService\(Type, string\) Method

Checks whether or not a service is registered with the given key\.

```csharp
bool ContainsService(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService(System.Type,string).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The service to check for\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService(System.Type,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to check with\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the service exists, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService_TType_(string)'></a>

## IServiceLibrary\.ContainsService\<TType\>\(string\) Method

Checks whether or not a service is registered with the given key\.

```csharp
bool ContainsService<TType>(string? key=null);
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService_TType_(string).TType'></a>

`TType`

The service to check for\.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.ContainsService_TType_(string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to check with\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the service exists, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.