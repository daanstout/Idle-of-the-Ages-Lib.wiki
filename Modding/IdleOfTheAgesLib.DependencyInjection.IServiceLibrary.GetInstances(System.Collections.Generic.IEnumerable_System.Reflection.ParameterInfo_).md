#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[IServiceLibrary](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.md 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary')

## IServiceLibrary.GetInstances(IEnumerable<ParameterInfo>) Method

Obtains instances for the provided [types](IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetInstances(System.Collections.Generic.IEnumerable_System.Reflection.ParameterInfo_).md#IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetInstances(System.Collections.Generic.IEnumerable_System.Reflection.ParameterInfo_).types 'IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetInstances(System.Collections.Generic.IEnumerable<System.Reflection.ParameterInfo>).types'),

```csharp
object[] GetInstances(System.Collections.Generic.IEnumerable<System.Reflection.ParameterInfo> types);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IServiceLibrary.GetInstances(System.Collections.Generic.IEnumerable_System.Reflection.ParameterInfo_).types'></a>

`types` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Reflection.ParameterInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Reflection.ParameterInfo 'System.Reflection.ParameterInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')

The parameters to obtain instances for.

#### Returns
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An [System.Array](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array') containing the instances in order.