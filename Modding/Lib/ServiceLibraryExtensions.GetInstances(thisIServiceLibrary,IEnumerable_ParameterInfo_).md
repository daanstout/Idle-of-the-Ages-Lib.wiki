#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Extensions\.ServiceLibrary](IdleOfTheAgesLib.Extensions.ServiceLibrary 'IdleOfTheAgesLib\.Extensions\.ServiceLibrary').[ServiceLibraryExtensions](ServiceLibraryExtensions 'IdleOfTheAgesLib\.Extensions\.ServiceLibrary\.ServiceLibraryExtensions')

## ServiceLibraryExtensions\.GetInstances\(this IServiceLibrary, IEnumerable\<ParameterInfo\>\) Method

Obtains instances for the provided [types](ServiceLibraryExtensions.GetInstances(thisIServiceLibrary,IEnumerable_ParameterInfo_)#IdleOfTheAgesLib.Extensions.ServiceLibrary.ServiceLibraryExtensions.GetInstances(thisIdleOfTheAgesLib.DependencyInjection.IServiceLibrary,System.Collections.Generic.IEnumerable_System.Reflection.ParameterInfo_).types 'IdleOfTheAgesLib\.Extensions\.ServiceLibrary\.ServiceLibraryExtensions\.GetInstances\(this IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary, System\.Collections\.Generic\.IEnumerable\<System\.Reflection\.ParameterInfo\>\)\.types')\.

```csharp
public static object?[] GetInstances(this IdleOfTheAgesLib.DependencyInjection.IServiceLibrary serviceLibrary, System.Collections.Generic.IEnumerable<System.Reflection.ParameterInfo> types);
```
#### Parameters

<a name='IdleOfTheAgesLib.Extensions.ServiceLibrary.ServiceLibraryExtensions.GetInstances(thisIdleOfTheAgesLib.DependencyInjection.IServiceLibrary,System.Collections.Generic.IEnumerable_System.Reflection.ParameterInfo_).serviceLibrary'></a>

`serviceLibrary` [IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')

The service library to get the instances from\.

<a name='IdleOfTheAgesLib.Extensions.ServiceLibrary.ServiceLibraryExtensions.GetInstances(thisIdleOfTheAgesLib.DependencyInjection.IServiceLibrary,System.Collections.Generic.IEnumerable_System.Reflection.ParameterInfo_).types'></a>

`types` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.Reflection\.ParameterInfo](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.parameterinfo 'System\.Reflection\.ParameterInfo')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The parameters to obtain instances for\.

#### Returns
[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')  
An [System\.Array](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array') containing the instances in order\.