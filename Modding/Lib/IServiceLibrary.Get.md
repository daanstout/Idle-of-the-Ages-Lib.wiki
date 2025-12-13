#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection').[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')

## IServiceLibrary\.Get Method

| Overloads | |
| :--- | :--- |
| [Get\(Type, string\)](IServiceLibrary.Get#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\(System\.Type, string\)') | Gets the instance for the requested [type](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\(System\.Type, string\)\.type')\. |
| [Get&lt;TType&gt;\(string\)](IServiceLibrary.Get#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\<TType\>\(string\)') | Gets the instance for the requested [TType](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\<TType\>\(string\)\.TType')\. |

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string)'></a>

## IServiceLibrary\.Get\(Type, string\) Method

Gets the instance for the requested [type](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).type 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\(System\.Type, string\)\.type')\.

```csharp
object Get(System.Type type, string? key=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type to get the instance for\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get(System.Type,string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific instance\.

#### Returns
[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')  
The requested instance\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string)'></a>

## IServiceLibrary\.Get\<TType\>\(string\) Method

Gets the instance for the requested [TType](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\<TType\>\(string\)\.TType')\.

```csharp
TType Get<TType>(string? key=null)
    where TType : class;
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType'></a>

`TType`

The type to get the instance for\.
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key to the specific instance\.

#### Returns
[TType](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.Get_TType_(string).TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.Get\<TType\>\(string\)\.TType')  
The requested instance\.