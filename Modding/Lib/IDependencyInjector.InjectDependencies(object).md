#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib\.DependencyInjection').[IDependencyInjector](IDependencyInjector 'IdleOfTheAgesLib\.DependencyInjection\.IDependencyInjector')

## IDependencyInjector\.InjectDependencies\(object\) Method

Injects an object with its dependencies through a function called: 

```csharp
InjectDependencies(...).
```

```csharp
IdleOfTheAgesLib.Result InjectDependencies(object target);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IDependencyInjector.InjectDependencies(object).target'></a>

`target` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The object to inject\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
Whether there were any issues with the injection\.

#### Exceptions

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')  
Thrown if [target](IDependencyInjector.InjectDependencies(object)#IdleOfTheAgesLib.DependencyInjection.IDependencyInjector.InjectDependencies(object).target 'IdleOfTheAgesLib\.DependencyInjection\.IDependencyInjector\.InjectDependencies\(object\)\.target') is null\.

[System\.ArgumentException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentexception 'System\.ArgumentException')  
Thrown if [target](IDependencyInjector.InjectDependencies(object)#IdleOfTheAgesLib.DependencyInjection.IDependencyInjector.InjectDependencies(object).target 'IdleOfTheAgesLib\.DependencyInjection\.IDependencyInjector\.InjectDependencies\(object\)\.target') does not contain a function called \`InjectDependencies\`\.