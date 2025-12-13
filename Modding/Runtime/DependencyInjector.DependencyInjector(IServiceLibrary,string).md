#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.DependencyInjection](IdleOfTheAgesRuntime.DependencyInjection 'IdleOfTheAgesRuntime\.DependencyInjection').[DependencyInjector](DependencyInjector 'IdleOfTheAgesRuntime\.DependencyInjection\.DependencyInjector')

## DependencyInjector\(IServiceLibrary, string\) Constructor

Initializes a new instance of the [DependencyInjector](DependencyInjector 'IdleOfTheAgesRuntime\.DependencyInjection\.DependencyInjector') class\.

```csharp
public DependencyInjector(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary serviceLibrary, string injectDependenciesMethodName="InjectDependencies");
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.DependencyInjector(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,string).serviceLibrary'></a>

`serviceLibrary` [IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.dependencyinjection.iservicelibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')

The service library to get the dependencies from\.

<a name='IdleOfTheAgesRuntime.DependencyInjection.DependencyInjector.DependencyInjector(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary,string).injectDependenciesMethodName'></a>

`injectDependenciesMethodName` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The method to call to inject dependencies in to an object\.