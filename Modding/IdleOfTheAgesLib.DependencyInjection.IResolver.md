#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection 'IdleOfTheAgesLib.DependencyInjection')

## IResolver Interface

A resolver to resolve a dependency to an instance.

```csharp
public interface IResolver
```

Derived  
&#8627; [IResolver&lt;TType&gt;](IdleOfTheAgesLib.DependencyInjection.IResolver_TType_ 'IdleOfTheAgesLib.DependencyInjection.IResolver<TType>')

| Properties | |
| :--- | :--- |
| [Factory](IdleOfTheAgesLib.DependencyInjection.IResolver.Factory 'IdleOfTheAgesLib.DependencyInjection.IResolver.Factory') | A factory that can be used to resolve the instance. |
| [IsSingleton](IdleOfTheAgesLib.DependencyInjection.IResolver.IsSingleton 'IdleOfTheAgesLib.DependencyInjection.IResolver.IsSingleton') | A boolean that indicates whether or not the target is a singleton. |

| Methods | |
| :--- | :--- |
| [Resolve(IServiceLibrary)](IdleOfTheAgesLib.DependencyInjection.IResolver.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary) 'IdleOfTheAgesLib.DependencyInjection.IResolver.Resolve(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') | Resolves the dependency to the instance, creating a new one if one doesn't exist yet. |
| [SetInstanceType(Type)](IdleOfTheAgesLib.DependencyInjection.IResolver.SetInstanceType(System.Type) 'IdleOfTheAgesLib.DependencyInjection.IResolver.SetInstanceType(System.Type)') | Sets the type created instances should be. |
| [ToInstance(object)](IdleOfTheAgesLib.DependencyInjection.IResolver.ToInstance(object) 'IdleOfTheAgesLib.DependencyInjection.IResolver.ToInstance(object)') | Sets the instance this resolver should use. |
