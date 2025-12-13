#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary')

## ServiceLibrary\.Get Method

| Overloads | |
| :--- | :--- |
| [Get\(Type, string\)](ServiceLibrary.Get#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get(System.Type,string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Get\(System\.Type, string\)') | Gets the instance for the requested [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get(System.Type,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Get\(System\.Type, string\)\.type')\. |
| [Get&lt;TType&gt;\(string\)](ServiceLibrary.Get#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Get\<TType\>\(string\)') | Gets the instance for the requested [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Get\<TType\>\(string\)\.TType')\. |

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get(System.Type,string)'></a>

## ServiceLibrary\.Get\(Type, string\) Method

Gets the instance for the requested [type](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get(System.Type,string).type 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Get\(System\.Type, string\)\.type')\.

```csharp
public object Get(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get(System.Type,string).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type to get the instance for\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get(System.Type,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific instance\.

Implements [Get\(Type, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary.get#idleoftheageslib-dependencyinjection-iservicelibrary-get(system-type-system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\(System\.Type,System\.String\)')

#### Returns
[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')  
The requested instance\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string)'></a>

## ServiceLibrary\.Get\<TType\>\(string\) Method

Gets the instance for the requested [TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Get\<TType\>\(string\)\.TType')\.

```csharp
public TType Get<TType>(string? key=null)
    where TType : class;
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string).TType'></a>

`TType`

The type to get the instance for\.
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific instance\.

Implements [Get&lt;TType&gt;\(string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary.get--1#idleoftheageslib-dependencyinjection-iservicelibrary-get--1(system-string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\`\`1\(System\.String\)')

#### Returns
[TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.Get\<TType\>\(string\)\.TType')  
The requested instance\.