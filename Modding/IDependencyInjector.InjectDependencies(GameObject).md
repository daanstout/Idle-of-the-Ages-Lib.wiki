#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib.DependencyInjection').[IDependencyInjector](IDependencyInjector 'IdleOfTheAgesLib.DependencyInjection.IDependencyInjector')

## IDependencyInjector.InjectDependencies(GameObject) Method

Injects [UnityEngine.MonoBehaviour](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.MonoBehaviour 'UnityEngine.MonoBehaviour')s on a [UnityEngine.GameObject](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.GameObject 'UnityEngine.GameObject') with dependencies through a function called:   
  
```csharp  
InjectDependencies(...).  
```

```csharp
IdleOfTheAgesLib.Result InjectDependencies(UnityEngine.GameObject gameObject);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.IDependencyInjector.InjectDependencies(UnityEngine.GameObject).gameObject'></a>

`gameObject` [UnityEngine.GameObject](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.GameObject 'UnityEngine.GameObject')

The gameobject to inject.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
Whether there were any issues with the injection.