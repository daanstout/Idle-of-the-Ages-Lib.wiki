#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection').[IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')

## IServiceLibrary\.GetAllServices Method

| Overloads | |
| :--- | :--- |
| [GetAllServices\(Type\)](IServiceLibrary.GetAllServices#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices(System.Type) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.GetAllServices\(System\.Type\)') | Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\. |
| [GetAllServices&lt;TType&gt;\(\)](IServiceLibrary.GetAllServices#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices_TType_() 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.GetAllServices\<TType\>\(\)') | Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\. |

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices(System.Type)'></a>

## IServiceLibrary\.GetAllServices\(Type\) Method

Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\.

```csharp
System.Collections.Generic.IEnumerable<object> GetAllServices(System.Type type);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices(System.Type).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type to search for\.

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
A list of all interfaces for the provided type\.

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices_TType_()'></a>

## IServiceLibrary\.GetAllServices\<TType\>\(\) Method

Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\.

```csharp
System.Collections.Generic.IEnumerable<TType> GetAllServices<TType>();
```
#### Type parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices_TType_().TType'></a>

`TType`

The type to search for\.

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TType](IServiceLibrary#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetAllServices_TType_().TType 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.GetAllServices\<TType\>\(\)\.TType')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
A list of all interfaces for the provided type\.