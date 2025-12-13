#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection').[ServiceLibrary](ServiceLibrary 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary')

## ServiceLibrary\.GetAllServices Method

| Overloads | |
| :--- | :--- |
| [GetAllServices\(Type\)](ServiceLibrary.GetAllServices#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices(System.Type) 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.GetAllServices\(System\.Type\)') | Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\. |
| [GetAllServices&lt;TType&gt;\(\)](ServiceLibrary.GetAllServices#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices_TType_() 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.GetAllServices\<TType\>\(\)') | Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\. |

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices(System.Type)'></a>

## ServiceLibrary\.GetAllServices\(Type\) Method

Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\.

```csharp
public System.Collections.Generic.IEnumerable<object> GetAllServices(System.Type type);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices(System.Type).type'></a>

`type` [System\.Type](https://learn.microsoft.com/en-us/dotnet/api/system.type 'System\.Type')

The type to search for\.

Implements [GetAllServices\(Type\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary.getallservices#idleoftheageslib-dependencyinjection-iservicelibrary-getallservices(system-type) 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.GetAllServices\(System\.Type\)')

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
A list of all interfaces for the provided type\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices_TType_()'></a>

## ServiceLibrary\.GetAllServices\<TType\>\(\) Method

Obtains a list of all services that are registered for a given type, regardless of the key they have been registered with\.

```csharp
public System.Collections.Generic.IEnumerable<TType> GetAllServices<TType>();
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices_TType_().TType'></a>

`TType`

The type to search for\.

Implements [GetAllServices&lt;TType&gt;\(\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary.getallservices--1 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\.GetAllServices\`\`1')

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TType](ServiceLibrary#IdleOfTheAgesRuntime.DependencyInjection.ServiceLibrary.GetAllServices_TType_().TType 'IdleOfTheAgesRuntime\.DependencyInjection\.ServiceLibrary\.GetAllServices\<TType\>\(\)\.TType')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
A list of all interfaces for the provided type\.