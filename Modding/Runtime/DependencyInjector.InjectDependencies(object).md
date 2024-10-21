#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime.DependencyInjection').[DependencyInjector](DependencyInjector 'IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector')

## DependencyInjector.InjectDependencies(object) Method

Injects an object with its dependencies through a function called:   
  
```csharp  
InjectDependencies(...).  
```

```csharp
public IdleOfTheAgesLib.Result InjectDependencies(object target);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.InjectDependencies(object).target'></a>

`target` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')

The object to inject.

Implements [InjectDependencies(object)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.DependencyInjection.IDependencyInjector.InjectDependencies#IdleOfTheAgesLib_DependencyInjection_IDependencyInjector_InjectDependencies_System_Object_ 'IdleOfTheAgesLib.DependencyInjection.IDependencyInjector.InjectDependencies(System.Object)')

#### Returns
[IdleOfTheAgesLib.Result](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result')  
Whether there were any issues with the injection.

#### Exceptions

[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown if [target](DependencyInjector.InjectDependencies(object)#IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.InjectDependencies(object).target 'IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.InjectDependencies(object).target') is null.

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Thrown if [target](DependencyInjector.InjectDependencies(object)#IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.InjectDependencies(object).target 'IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.InjectDependencies(object).target') does not contain a function called `InjectDependencies`.