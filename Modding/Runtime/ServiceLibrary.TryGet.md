#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary')

## ServiceLibrary\.TryGet Method

| Overloads | |
| :--- | :--- |
| [TryGet\(Type, object, string\)](ServiceLibrary.TryGet#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.TryGet\(System\.Type, object, string\)') | Tries to get the instance for the requested [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.TryGet\(System\.Type, object, string\)\.type')\. |
| [TryGet&lt;TType&gt;\(TType, string\)](ServiceLibrary.TryGet#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.TryGet\<TType\>\(TType, string\)') | Tries to get the instance for the requested [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.TryGet\<TType\>\(TType, string\)\.TType')\. |

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string)'></a>

## ServiceLibrary\.TryGet\(Type, object, string\) Method

Tries to get the instance for the requested [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.TryGet\(System\.Type, object, string\)\.type')\.

```csharp
public bool TryGet(System.Type type, out object? result, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type to get the instance for\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string).result'></a>

`result` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The instance\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet(System.Type,object,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific instance\.

Implements [TryGet\(Type, object, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary.tryget#idleoftheageslib-dependencyinjection-iservicelibrary-tryget(system-type-system-object@-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\(System\.Type,System\.Object@,System\.String\)')

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the instance was succesfully found\. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string)'></a>

## ServiceLibrary\.TryGet\<TType\>\(TType, string\) Method

Tries to get the instance for the requested [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.TryGet\<TType\>\(TType, string\)\.TType')\.

```csharp
public bool TryGet<TType>(out TType? result, string? key=null);
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).TType'></a>

`TType`

The type to get the instance for\.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).result'></a>

`result` [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.TryGet\<TType\>\(TType, string\)\.TType')

The instance\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.TryGet_TType_(TType,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific instance\.

Implements [TryGet&lt;TType&gt;\(TType, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary.tryget--1#idleoftheageslib-dependencyinjection-iservicelibrary-tryget--1(--0@-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.TryGet\`\`1\(\`\`0@,System\.String\)')

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the instance was succesfully found\. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.