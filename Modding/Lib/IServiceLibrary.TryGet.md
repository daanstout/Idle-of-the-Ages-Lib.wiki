#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection').[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')

## IServiceLibrary\.TryGet Method

| Overloads | |
| :--- | :--- |
| [TryGet\(Type, object, string\)](IServiceLibrary.TryGet#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\(System\.Type, object, string\)') | Tries to get the instance for the requested [type](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\(System\.Type, object, string\)\.type')\. |
| [TryGet&lt;TType&gt;\(TType, string\)](IServiceLibrary.TryGet#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\<TType\>\(TType, string\)') | Tries to get the instance for the requested [TType](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\<TType\>\(TType, string\)\.TType')\. |

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string)'></a>

## IServiceLibrary\.TryGet\(Type, object, string\) Method

Tries to get the instance for the requested [type](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\(System\.Type, object, string\)\.type')\.

```csharp
bool TryGet(System.Type type, out object? result, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type to get the instance for\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).result'></a>

`result` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The instance\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet(System.Type,object,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific instance\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the instance was succesfully found\. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string)'></a>

## IServiceLibrary\.TryGet\<TType\>\(TType, string\) Method

Tries to get the instance for the requested [TType](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\<TType\>\(TType, string\)\.TType')\.

```csharp
bool TryGet<TType>(out TType? result, string? key=null);
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).TType'></a>

`TType`

The type to get the instance for\.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).result'></a>

`result` [TType](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\<TType\>\(TType, string\)\.TType')

The instance\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.TryGet_TType_(TType,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific instance\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the instance was succesfully found\. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.