#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection').[DependencyInjector](DependencyInjector 'IdleOfTheAgesRuntime\.DependencyInjection\.DependencyInjector')

## DependencyInjector\.InjectDependencies\(object\) Method

Injects an object with its dependencies through a function called: 

```csharp
InjectDependencies(...).
```

```csharp
public IdleOfTheAgesLib.Result InjectDependencies(object target);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.InjectDependencies(object).target'></a>

`target` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The object to inject\.

Implements [InjectDependencies\(object\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.idependencyinjector.injectdependencies#idleoftheageslib-dependencyinjection-idependencyinjector-injectdependencies(system-object) 'IdleOfTheAgesLib\.DependencyInjection\.IDependencyInjector\.InjectDependencies\(System\.Object\)')

#### Returns
[IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result')  
Whether there were any issues with the injection\.

#### Exceptions

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')  
Thrown if [target](DependencyInjector.InjectDependencies(object)#IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.InjectDependencies(object).target 'IdleOfTheAgesRuntime\.DependencyInjection\.DependencyInjector\.InjectDependencies\(object\)\.target') is null\.

[System\.ArgumentException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentexception 'System\.ArgumentException')  
Thrown if [target](DependencyInjector.InjectDependencies(object)#IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.InjectDependencies(object).target 'IdleOfTheAgesRuntime\.DependencyInjection\.DependencyInjector\.InjectDependencies\(object\)\.target') does not contain a function called \`InjectDependencies\`\.